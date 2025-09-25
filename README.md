<script>
    let score = 0;
    let fillBlanksCorrect = 0;
    let matchingCorrect = 0;
    let multipleChoiceCorrect = 0;

    let selectedWord = null;
    let selectedMeaning = null;
    let matchedPairs = [];

    const scoreElement = document.getElementById("score");

    // Matching definitions
    const definitions = [
        { meaning: "hill", text: "A naturally raised area of land, not as high as a mountain" },
        { meaning: "on the side", text: "Located at or to the side of something" },
        { meaning: "halfway", text: "At the middle point between two others" },
        { meaning: "boarding", text: "The action of getting on a vehicle, aircraft, or ship" },
        { meaning: "ugly", text: "Unpleasant or repulsive to look at; unattractive" },
        { meaning: "flat", text: "Having a level surface without raised areas" },
        { meaning: "behind", text: "At or to the far side of something" }
    ];

    // Sentences for fill-in-the-blanks
    const sentences = [
        { text: "We climbed to the top of the <input type='text' class='fill-blank' data-answer='hill' placeholder='answer'> to enjoy the view." },
        { text: "There's a small path <input type='text' class='fill-blank' data-answer='on the side' placeholder='answer'> of the main road." },
        { text: "We're <input type='text' class='fill-blank' data-answer='halfway' placeholder='answer'> through the project and everything is on schedule." },
        { text: "<input type='text' class='fill-blank' data-answer='boarding' placeholder='answer'> for flight 247 will begin in 15 minutes." },
        { text: "The old building was considered <input type='text' class='fill-blank' data-answer='ugly' placeholder='answer'> by most people in the neighborhood." },
        { text: "The Netherlands is known for its <input type='text' class='fill-blank' data-answer='flat' placeholder='answer'> landscape." },
        { text: "The garden is located <input type='text' class='fill-blank' data-answer='behind' placeholder='answer'> the house." }
    ];

    // Insert sentences dynamically
    const fillContainer = document.getElementById("fill-gaps-container");
    sentences.forEach(s => {
        const div = document.createElement("div");
        div.classList.add("question");
        div.innerHTML = `<h3>${s.text}</h3>`;
        fillContainer.appendChild(div);
    });

    // Insert matching definitions
    const meaningsContainer = document.getElementById("meanings-container");
    definitions.sort(() => Math.random() - 0.5).forEach(def => {
        const div = document.createElement("div");
        div.classList.add("match-item");
        div.setAttribute("data-meaning", def.meaning);
        div.innerText = def.text;
        div.onclick = () => selectMatch(div);
        meaningsContainer.appendChild(div);
    });

    // Section navigation
    function showSection(id) {
        document.querySelectorAll(".game-section").forEach(sec => sec.classList.remove("active"));
        document.querySelectorAll(".nav-btn").forEach(btn => btn.classList.remove("active"));
        document.getElementById(id).classList.add("active");
        event.target.classList.add("active");
    }

    // Fill-in-the-blanks check
    function checkFillBlanks() {
        fillBlanksCorrect = 0;
        document.querySelectorAll(".fill-blank").forEach(input => {
            let correct = input.dataset.answer.toLowerCase();
            if (input.value.trim().toLowerCase() === correct) {
                input.classList.add("correct");
                input.classList.remove("incorrect");
                fillBlanksCorrect++;
            } else {
                input.classList.add("incorrect");
                input.classList.remove("correct");
            }
        });
        updateScore();
    }

    function resetFillBlanks() {
        document.querySelectorAll(".fill-blank").forEach(input => {
            input.value = "";
            input.classList.remove("correct", "incorrect");
        });
        fillBlanksCorrect = 0;
        updateScore();
    }

    // Matching
    function selectMatch(element) {
        if (element.classList.contains("matched")) return;

        if (element.dataset.word) {
            if (selectedWord) selectedWord.classList.remove("selected");
            selectedWord = element;
            element.classList.add("selected");
        } else if (element.dataset.meaning) {
            if (selectedMeaning) selectedMeaning.classList.remove("selected");
            selectedMeaning = element;
            element.classList.add("selected");
        }

        if (selectedWord && selectedMeaning) {
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                selectedWord.classList.add("matched");
                selectedMeaning.classList.add("matched");
                matchedPairs.push(selectedWord.dataset.word);
            }
            selectedWord.classList.remove("selected");
            selectedMeaning.classList.remove("selected");
            selectedWord = null;
            selectedMeaning = null;
        }
    }

    function checkMatching() {
        matchingCorrect = matchedPairs.length;
        const feedback = document.getElementById("matching-feedback");
        feedback.style.display = "block";
        if (matchingCorrect === definitions.length) {
            feedback.textContent = "Perfect! All matches are correct 🎉";
            feedback.className = "feedback correct";
        } else {
            feedback.textContent = `You matched ${matchingCorrect} out of ${definitions.length}`;
            feedback.className = "feedback incorrect";
        }
        updateScore();
    }

    function resetMatching() {
        document.querySelectorAll(".match-item").forEach(item => {
            item.classList.remove("matched", "selected");
        });
        matchedPairs = [];
        matchingCorrect = 0;
        updateScore();
        document.getElementById("matching-feedback").style.display = "none";
    }

    // Multiple Choice
    function selectOption(el, correct) {
        const parent = el.closest(".question");
        const feedback = parent.querySelector(".feedback");

        parent.querySelectorAll(".option").forEach(opt => opt.classList.remove("selected", "correct", "incorrect"));
        el.classList.add("selected");

        if (correct) {
            el.classList.add("correct");
            feedback.textContent = "Correct!";
            feedback.className = "feedback correct";
            multipleChoiceCorrect++;
        } else {
            el.classList.add("incorrect");
            feedback.textContent = "Incorrect, try again.";
            feedback.className = "feedback incorrect";
        }
        feedback.style.display = "block";
        updateScore();
    }

    function resetMultipleChoice() {
        document.querySelectorAll(".option").forEach(opt => opt.classList.remove("selected", "correct", "incorrect"));
        document.querySelectorAll("#multiple-choice .feedback").forEach(f => f.style.display = "none");
        multipleChoiceCorrect = 0;
        updateScore();
    }

    // Score
    function updateScore() {
        score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
        scoreElement.textContent = score;
    }
</script>
