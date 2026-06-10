const mainContainer = document.getElementById("mainContainer");
const loginForm     = document.getElementById("loginForm");

setTimeout(() => {
    mainContainer.classList.add("show");

    // If the server returned an error, shake the card after it fades in
    const errorEl = document.querySelector(".error");
    if (errorEl) {
        triggerShake();
    }
}, 1600);

function triggerShake() {
    if (!loginForm) return;
    loginForm.classList.remove("shake");
    void loginForm.offsetWidth;
    loginForm.classList.add("shake");
    loginForm.addEventListener(
        "animationend",
        () => {
            loginForm.classList.remove("shake");
        },
        { once: true }
    );
}

// Client-side: shake on empty submit attempt before the request hits the server
if (loginForm) {
    loginForm.addEventListener("submit", (e) => {
        const username =
        loginForm.querySelector(
            "input[name='username']"
        ).value.trim();
        const password =
        loginForm.querySelector(
            "input[name='password']"
        ).value.trim();
        if (!username || !password) {
            e.preventDefault();
            triggerShake();
        }
    });
}

function updateClock() {
    const now = new Date();
    const future = new Date(now.getTime() + (8 * 60 * 60 * 1000));
    document.getElementById("clock").innerHTML = future.toLocaleTimeString();
}

setInterval(updateClock, 1000);
updateClock();

// too many failed attempts countdown
const lockoutBox =
document.querySelector(
    ".lockout-box"
);

if(lockoutBox){

    let seconds =
    parseInt(
        lockoutBox.dataset.remaining
    );

    const countdown =
    document.getElementById(
        "countdown"
    );

    const timer =
    setInterval(() => {

        seconds--;

        const mins =
        Math.floor(seconds / 60);

        const secs =
        seconds % 60;

        countdown.innerText =
        String(mins).padStart(2,'0')
        + ':'
        +
        String(secs).padStart(2,'0');

        if(seconds <= 0){

            clearInterval(timer);

            location.reload();
        }

    },1000);
}