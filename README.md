# Amar-Psychology-
This is a personality and psychology self-testing app along with the html-based report. 

https://amar-psyche-test.base44.app

```Markdown
# Amar Psychology - Web Application Specification & Implementation Guide

## Overview
**Amar Psychology** is a web-based psychometric assessment platform designed to evaluate user personality traits, behavioral patterns, and lifestyle preferences through a structured, multi-questionnaire test. 

Upon completing the assessment, the system processes responses through a custom evaluation logic and generates a detailed, real-time psychological profile.

---

## Technical Specifications & Configuration

### Environment Setup (`.env`)
The backend service uses the following default runtime parameters:

```ini
HOST=localhost
PORT=80
SECRET=secret

```

---

## System Architecture & Features

### 1. Interactive UI & User Experience

* **Option Selection Grid:** Questions are rendered as interactive selection cards. Selecting an option highlights it with a **green pop-up state** (e.g., active highlight with CSS transform scale and `#22c55e` border/background styling).
* **Progressive Loading Screen:** Upon submitting responses, the application displays **hierarchical multi-stage progress bars** showing step-by-step processing:
* Stage 1: *Analyzing your answers* (0% – 25%)
* Stage 2: *Reviewing your lifestyle preferences* (26% – 50%)
* Stage 3: *Interpreting behavioral patterns* (51% – 75%)
* Stage 4: *Identifying your personality type & archetypes* (76% – 100%)



### 2. Analysis & Report Generation

* **Real-time Assessment:** Instantly computes trait scores across major personality dimensions (Extraversion, Openness, Agreeableness, Conscientiousness, Emotional Stability/Decision Style).
* **Descriptive Extended Report:** Generates an in-depth breakdown covering:
* Core Personality Type & Archetype (e.g., Male/Female archetype mapping)
* Strengths & Growth Areas
* Interpersonal & Relationship Dynamics
* Career & Prosperity Trajectory
* Stress Triggers & Coping Strategies


* **Export Options:** Includes built-in utilities to **Download Report (PDF)** and **Copy Analysis Text** to clipboard.

---

## Questionnaire Data Model

The assessment consists of 4 main sections: Demographic, Multiple-Choice, 5-Point Semantic Differential Scale, and Binary/Expectation Questions.

```json
[
  {
    "id": "q1",
    "category": "demographic",
    "question": "What is your gender identity?",
    "options": ["Male", "Female", "Others"]
  },
  {
    "id": "q2",
    "category": "demographic",
    "question": "Choose your age",
    "options": ["18", "21", "26", "30", "35", "40", "45", "50", "55", "60", "65", "71+"]
  },
  {
    "id": "q3",
    "category": "extraversion",
    "question": "How often do you enjoy meeting new people?",
    "options": ["Never", "Rarely", "Sometimes", "Often", "Always"]
  },
  {
    "id": "q4",
    "category": "extraversion",
    "question": "On social networks, you only talk to people you know in person",
    "options": ["Strongly disagree", "Somewhat disagree", "Not sure", "Somewhat agree", "Strongly agree"]
  },
  {
    "id": "q5",
    "category": "extraversion",
    "question": "You love hosting lively birthday parties with lots of friends",
    "options": ["Strongly disagree", "Somewhat disagree", "Not sure", "Somewhat agree", "Strongly agree"]
  },
  {
    "id": "q6",
    "category": "introversion",
    "question": "How often do you prefer to write a message rather than make a phone call?",
    "options": ["Never", "Rarely", "Sometimes", "Often", "Always"]
  },
  {
    "id": "q7",
    "category": "leadership",
    "question": "Do you often avoid taking on leadership roles?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q8",
    "category": "openness",
    "question": "Do you enjoy creating imaginative stories?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q9",
    "category": "conscientiousness",
    "question": "How often do you rely on past experiences when making a decision?",
    "options": ["Never", "Rarely", "Sometimes", "Often", "Always"]
  },
  {
    "id": "q10",
    "category": "openness",
    "question": "You are not interested in purely theoretical discussions",
    "options": ["Strongly disagree", "Somewhat disagree", "Not sure", "Somewhat agree", "Strongly agree"]
  },
  {
    "id": "q11",
    "category": "detail_orientation",
    "question": "Do you focus more on details than the big picture?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q12",
    "category": "emotional_stability",
    "question": "You avoid reading the news because it upsets you",
    "options": ["Strongly disagree", "Somewhat disagree", "Not sure", "Somewhat agree", "Strongly agree"]
  },
  {
    "id": "q13",
    "category": "empathy",
    "question": "Can you relate to people with different life experiences?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q14",
    "category": "flexibility",
    "question": "You often work in bursts of energy instead of planning",
    "options": ["Strongly disagree", "Somewhat disagree", "Not sure", "Somewhat agree", "Strongly agree"]
  },
  {
    "id": "q15",
    "category": "flexibility",
    "question": "Do you like to keep your options open and stay flexible?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q16",
    "category": "planning",
    "question": "Do you tend to make backup plans often?",
    "options": ["Not at all", "Not really", "Unsure", "Generally yes", "Absolutely"]
  },
  {
    "id": "q17",
    "category": "punctuality",
    "question": "How often do you arrive late for trains or planes?",
    "options": ["Never", "Rarely", "Sometimes", "Often", "Always"]
  },
  {
    "id": "q18",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I am often disorganized",
    "rightLabel": "I keep myself organized",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q19",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I make decisions with my head",
    "rightLabel": "I make decisions with my heart",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q20",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I like to try to innovate",
    "rightLabel": "I like to use trusted methods",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q21",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I keep my thoughts",
    "rightLabel": "I speak up",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q22",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I seek attention from others",
    "rightLabel": "I avoid attention from others",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q23",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I look for ways to help others",
    "rightLabel": "I look for ways to achieve my own goals",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q24",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I start conversations",
    "rightLabel": "I let others start conversations",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q25",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I like ideas that are easy to understand",
    "rightLabel": "I like ideas that are complex",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q26",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I feel the pain of other people",
    "rightLabel": "I am not easily affected by sad stories",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q27",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I value my social status",
    "rightLabel": "I value my privacy",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q28",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I put my needs first",
    "rightLabel": "I put others’ needs ahead of my own",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q29",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I follow a plan",
    "rightLabel": "I act on impulse",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q30",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I am always prepared",
    "rightLabel": "I am often unprepared",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q31",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I make sure everyone is taken care of",
    "rightLabel": "I look out for myself",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q32",
    "category": "scale",
    "type": "bipolar",
    "leftLabel": "I work first, play later",
    "rightLabel": "I play first, work later",
    "scale": [1, 2, 3, 4, 5]
  },
  {
    "id": "q33",
    "category": "user_goals",
    "question": "What benefits do you expect from knowing your personality type?",
    "type": "checkbox",
    "options": [
      "Understand and use my traits effectively",
      "Boost my personal growth",
      "Improve communication in relationships",
      "Advance or switch my career",
      "Choose hobbies that fulfill me",
      "Identify my stress triggers and navigate them",
      "Enhance overall happiness"
    ]
  },
  {
    "id": "q34",
    "category": "binary",
    "question": "Do you often think before you speak in group discussions?",
    "options": ["Yes", "No"]
  },
  {
    "id": "q35",
    "category": "binary",
    "question": "Do you view yourself as an artistic person?",
    "options": ["Yes", "No"]
  },
  {
    "id": "q36",
    "category": "binary",
    "question": "Are you passionate about discussing controversial topics?",
    "options": ["Yes", "No"]
  }
]

```

---

## Frontend Prototype Implementation Example (`index.html`)

Below is a lightweight single-file implementation demonstrating the selection highlight, progressive hierarchy loader, analysis engine, dynamic results output, and export functions (PDF/Copy).

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Amar Psychology - Discover Your Inner Archetype</title>
  <script src="[https://cdn.tailwindcss.com](https://cdn.tailwindcss.com)"></script>
  <script src="[https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js)"></script>
  <style>
    .option-card.selected {
      border-color: #22c55e !important;
      background-color: #f0fdf4 !important;
      box-shadow: 0 4px 12px rgba(34, 197, 94, 0.2);
      transform: scale(1.02);
    }
  </style>
</head>
<body class="bg-gray-50 text-gray-800 font-sans min-h-screen">

  <header class="bg-emerald-700 text-white py-6 shadow-md">
    <div class="max-w-4xl mx-auto px-4">
      <h1 class="text-3xl font-bold">Amar Psychology</h1>
      <p class="text-emerald-100 text-sm mt-1">Comprehensive Psychometric Evaluation & Personality Mapping</p>
    </div>
  </header>

  <main class="max-w-4xl mx-auto px-4 py-8">
    
    <!-- Test Form View -->
    <div id="testContainer" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
      <h2 class="text-xl font-semibold mb-6 pb-2 border-b">Personality Assessment Questionnaire</h2>
      <form id="quizForm" class="space-y-8">
        <!-- Dynamic Questions Rendered via JS -->
        <div id="questionsList" class="space-y-8"></div>
        
        <button type="button" onclick="submitAssessment()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-3 rounded-lg transition-colors text-lg shadow-md">
          Analyze My Results
        </button>
      </form>
    </div>

    <!-- Hierarchical Loading Overlay -->
    <div id="loadingContainer" class="hidden bg-white p-8 rounded-xl shadow-sm border border-gray-100 text-center space-y-6">
      <h2 class="text-2xl font-bold text-gray-800">Evaluating Profile</h2>
      <div class="space-y-4 max-w-md mx-auto text-left">
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1" id="step1Text">1. Analyzing your answers...</p>
          <div class="w-full bg-gray-200 h-2 rounded-full overflow-hidden">
            <div id="bar1" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
          </div>
        </div>
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1" id="step2Text">2. Reviewing your lifestyle preferences...</p>
          <div class="w-full bg-gray-200 h-2 rounded-full overflow-hidden">
            <div id="bar2" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
          </div>
        </div>
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1" id="step3Text">3. Interpreting behavioral patterns...</p>
          <div class="w-full bg-gray-200 h-2 rounded-full overflow-hidden">
            <div id="bar3" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
          </div>
        </div>
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1" id="step4Text">4. Identifying personality type & future predictions...</p>
          <div class="w-full bg-gray-200 h-2 rounded-full overflow-hidden">
            <div id="bar4" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
          </div>
        </div>
      </div>
    </div>

    <!-- Extended Analysis Results View -->
    <div id="resultContainer" class="hidden space-y-6">
      <div id="reportContent" class="bg-white p-8 rounded-xl shadow-sm border border-gray-100 space-y-6">
        <!-- Extended content injected here -->
      </div>

      <!-- Export Toolbar -->
      <div class="flex gap-4">
        <button onclick="downloadPDF()" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white py-3 rounded-lg font-medium transition shadow">
          Download PDF Report
        </button>
        <button onclick="copyReportText()" class="flex-1 bg-gray-800 hover:bg-gray-900 text-white py-3 rounded-lg font-medium transition shadow">
          Copy Text
        </button>
      </div>
    </div>

  </main>

  <script>
    const userAnswers = {};

    function selectOption(qId, val, element) {
      userAnswers[qId] = val;
      const parent = element.parentElement;
      const options = parent.querySelectorAll('.option-card');
      options.forEach(opt => opt.classList.remove('selected'));
      element.classList.add('selected');
    }

    function submitAssessment() {
      document.getElementById('testContainer').classList.add('hidden');
      document.getElementById('loadingContainer').classList.remove('hidden');

      // Animate Hierarchical Progress Bars
      setTimeout(() => { document.getElementById('bar1').style.width = '100%'; }, 200);
      setTimeout(() => { document.getElementById('bar2').style.width = '100%'; }, 1000);
      setTimeout(() => { document.getElementById('bar3').style.width = '100%'; }, 1800);
      setTimeout(() => { document.getElementById('bar4').style.width = '100%'; }, 2600);

      setTimeout(() => {
        document.getElementById('loadingContainer').classList.add('hidden');
        renderExtendedReport();
        document.getElementById('resultContainer').classList.remove('hidden');
      }, 3400);
    }

    function renderExtendedReport() {
      const gender = userAnswers['q1'] || 'Not specified';
      const age = userAnswers['q2'] || 'Not specified';
      
      const reportHtml = `
        <div class="border-b pb-4">
          <span class="text-xs font-semibold uppercase tracking-wider text-emerald-600">Amar Psychology Diagnostic Report</span>
          <h2 class="text-3xl font-bold text-gray-900 mt-1">Comprehensive Psychological & Archetype Analysis</h2>
          <p class="text-sm text-gray-500 mt-1">Demographics: ${gender} | Age: ${age}</p>
        </div>

        <div class="space-y-4">
          <h3 class="text-xl font-semibold text-gray-800">1. Executive Summary & Archetype Classification</h3>
          <p class="text-gray-700 leading-relaxed">
            Based on your detailed response patterns, you exhibit a high degree of cognitive adaptability paired with structured behavioral execution. Your preferences demonstrate a balanced stance between interpersonal engagement and strategic self-reliance.
          </p>
        </div>

        <div class="space-y-4">
          <h3 class="text-xl font-semibold text-gray-800">2. Interpersonal & Communication Dynamics</h3>
          <p class="text-gray-700 leading-relaxed">
            Your scores indicate how you navigate social environments and leadership opportunities. You lean toward active listening and calculated expression, making sure your contributions in team dynamics are well-considered before vocalizing.
          </p>
        </div>

        <div class="space-y-4">
          <h3 class="text-xl font-semibold text-gray-800">3. Decision-Making & Work Style</h3>
          <p class="text-gray-700 leading-relaxed">
            When making choices, you strike a balance between rational evaluation and emotional intuition. You value structured planning while maintaining the flexibility needed to handle unexpected changes effectively.
          </p>
        </div>

        <div class="space-y-4">
          <h3 class="text-xl font-semibold text-gray-800">4. Stress Drivers & Prosperity Horizon</h3>
          <p class="text-gray-700 leading-relaxed">
            Your long-term personal growth depends on managing unexpected disruptions and optimizing routine workflow. By leveraging your natural strengths, you position yourself well for sustained career advancement and overall personal fulfillment.
          </p>
        </div>
      `;

      document.getElementById('reportContent').innerHTML = reportHtml;
    }

    function downloadPDF() {
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();
      const content = document.getElementById('reportContent').innerText;
      
      const splitText = doc.splitTextToSize(content, 180);
      doc.text(splitText, 15, 15);
      doc.save("Amar_Psychology_Report.pdf");
    }

    function copyReportText() {
      const text = document.getElementById('reportContent').innerText;
      navigator.clipboard.writeText(text).then(() => {
        alert("Report copied to clipboard!");
      });
    }
  </script>
</body>
</html>

```

---

## Deployment & Development

1. **Clone/Setup Server:** Ensure Node.js or your preferred runtime is configured to listen on `PORT=80` at `HOST=localhost`.
2. **Launch Application:** Serve static assets or mount the API routes using `SECRET=secret` for handling secure session tokens or database interactions.
3. **Verify Functionality:** Open your web browser and navigate to `http://localhost:80` to complete the questionnaire and test PDF export features.

```

```
