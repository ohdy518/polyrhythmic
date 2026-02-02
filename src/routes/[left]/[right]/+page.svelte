<script>
    import { browser } from '$app/environment';
    import { page } from '$app/state'
    import { animate } from 'animejs';

    const STEPS_LEFT = parseInt(page.params.left)
    const STEPS_RIGHT = parseInt(page.params.right)

    let score = 0;
    let scoreElement;

    let total = 0;

    let currentLeft = 0
    let currentRight = 0

    let fillLeftEl;
    let fillRightEl;

    let currentLeftHeight = 0;
    let currentRightHeight = 0;

    let leftTimings = []
    let rightTimings = []

    let leftClock;
    let rightClock;

    let tempLeftClock
    let tempRightClock

    function getTargetCurrent(target) {
        if (target === fillLeftEl) {
            return currentLeft;
        }
        if (target === fillRightEl) {
            return currentRight;
        }
    }

    function gcd(a, b) {
        return !b ? a : gcd(b, a % b);
    }

    function lcm(a, b) {
        return (a * b) / gcd(a, b);
    }

    const lastFive = (items) => items.slice(-5);
    const average = array => array.reduce((a, b) => a + b) / array.length;

    const handleLeft = () => {
        if (!leftClock) {
            leftClock = Date.now()
        } else {
            tempLeftClock = Date.now()
            leftTimings.push(tempLeftClock - leftClock);
            leftClock = tempLeftClock;
        }

        currentLeft++;
        total++;

        currentLeftHeight = grow(
            fillLeftEl,
            currentLeftHeight,
            1 / STEPS_LEFT,
        );
        if (currentLeft === STEPS_LEFT) {
            currentLeft = 0;
            currentLeftHeight = 0;
        }

        if (total === (STEPS_LEFT + STEPS_RIGHT) * 8) {
            calculateResult()
        }
    };

    const handleRight = () => {
        if (!rightClock) {
            rightClock = Date.now()
        } else {
            tempRightClock = Date.now()
            rightTimings.push(tempRightClock - rightClock);
            rightClock = tempRightClock;
        }

        currentRight++;
        total++;

        currentRightHeight = grow(
            fillRightEl,
            currentRightHeight,
            1 / STEPS_RIGHT,
        );
        if (currentRight === STEPS_RIGHT) {
            currentRight = 0;
            currentRightHeight = 0;
        }

        if (total === (STEPS_LEFT + STEPS_RIGHT) * 8) {
            calculateResult()
        }
    };

    const grow = (target, currentHeight, stepPercent) => {
        if (!target) return currentHeight;

        const step = window.innerHeight * stepPercent;
        const nextHeight = Math.min(window.innerHeight, currentHeight + step);

        animate(target, {
            height: `${nextHeight}px`,
            opacity: 1,
            duration: 125,
            easing: 'inOutExpo',

        }).then(()=>{
            let current = getTargetCurrent(target);
            if (current === 0) {
                resetFill(target)
            }

        });

        return nextHeight;
    };

    const resetFill = (target) => {
        if (!target) return 0;

        animate(target, {
            delay: 25,
            opacity: 0,
            duration: 75,
            easing: 'inOutExpo',
        }).then(()=> {
            animate(target, {
                height: '0px',
                opacity: 1,
                duration: 0
            })
        });

        return 0;
    };

    if (browser) {
        const onKeyDown = (event) => {
            if (event.key === 'a') {
                handleLeft();
            }

            if (event.key === 'l') {
                handleRight();
            }
        };

        window.addEventListener('keydown', onKeyDown);
    }

    function getStandardDeviation(array) {
        const n = array.length
        const mean = array.reduce((a, b) => a + b) / n
        return Math.sqrt(array.map(x => Math.pow(x - mean, 2)).reduce((a, b) => a + b) / n)
    }

    function calculateResult() {
        let leftAverage = average(leftTimings);
        let rightAverage = average(rightTimings);
        let leftBarTime = leftAverage * STEPS_LEFT;
        let rightBarTime = rightAverage * STEPS_RIGHT;
        let barTimeDelta = Math.abs(leftBarTime - rightBarTime);
        let leftSD = getStandardDeviation(leftTimings);
        let rightSD = getStandardDeviation(rightTimings);

        console.log(leftTimings)
        console.log(rightTimings)

        console.log(barTimeDelta);
        console.log(leftSD);
        console.log(rightSD);

        let a = Math.max( 30 * Math.log((barTimeDelta+6)/30), -25)
        let b = 15 * Math.log((leftSD+3)/9)
        let c = 15 * Math.log((rightSD+3)/9)

        score = Math.min((100 - (a+b+c)), 100)
        scoreElement.hidden = false
    }
</script>

<div class="w-screen h-screen bg-zinc-950 text-zinc-50 inter font-bold text-5xl flex">
    <div id="left" class="flex-1 text-center relative overflow-hidden">
        <div
            class="absolute bottom-0 left-0 h-0 w-full bg-sky-500"
            bind:this={fillLeftEl}
        ></div>
        <button
            class="absolute inset-0 h-full w-full opacity-0"
            type="button"
            aria-label="Grow left fill"
            on:click={handleLeft}
        ></button>
    </div>
    <div id="right" class="flex-1 relative overflow-hidden">
        <div
            class="absolute bottom-0 left-0 h-0 w-full bg-orange-400"
            bind:this={fillRightEl}
        ></div>
        <button
            class="absolute inset-0 h-full w-full opacity-0"
            type="button"
            aria-label="Grow right fill"
            on:click={handleRight}
        ></button>
    </div>
    <div class="absolute top-[50%] left-[50%] -translate-x-1/2 -translate-y-1/2 flex flex-col items-center gap-2">
        <span class="opacity-50"> {STEPS_LEFT} to {STEPS_RIGHT} </span>
        <span>{Math.floor(total/(STEPS_LEFT+STEPS_RIGHT))+1} of 8</span>
    </div>
    <div id="left-text" class="absolute top-[50%] left-[25%] -translate-x-1/2 -translate-y-1/2 text-9xl flex flex-col items-center gap-1">
        <span>{currentLeft ? currentLeft : STEPS_LEFT}</span>
<!--        <span bind:this={leftJudgement} class="text-3xl text-emerald-500 bg-zinc-50 py-0.5 w-48 text-center">{currentLeftBPM} BPM</span>-->
    </div>
    <div id="right-text" class="absolute top-[50%] left-[75%] -translate-x-1/2 -translate-y-1/2 text-9xl flex flex-col items-center gap-1">
        <span>{currentRight?currentRight:STEPS_RIGHT}</span>
<!--        <span bind:this={rightJudgement} class="text-3xl text-emerald-500 bg-zinc-50 py-0.5 w-48 text-center">{currentRightBPM} BPM</span>-->
    </div>
    <div bind:this={scoreElement} id="center-text" class="absolute top-[60%] left-[50%] -translate-x-1/2 -translate-y-1/2 text-5xl bg-zinc-50 text-zinc-950 py-2 px-8" hidden>Score: {score.toFixed(0)}</div>
</div>
