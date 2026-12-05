# PS3: Personalized Early-Risk Detector for Chronic Diseases (enhanced prompt)

> 24-hour hackathon build prompt, bulletified. Source: Minakshi's PS prompt set. Paste into an AI assistant for planning only; the team must lead design, build and validation (Udbhav AI rule).

- Act as a healthcare AI product architect, applied machine learning engineer, and responsible digital health technology lead.
- Analyze the problem statement: "Personalized Early-Risk Detector for Chronic Diseases".
- The proposed application analyzes lifestyle habits, food choices, climate exposure, and medical history to estimate early risk for chronic diseases such as diabetes, hypertension, and heart disease.
- It must collect user information through a questionnaire, generate risk estimates, explain contributing factors, and provide personalized prevention and lifestyle recommendations.

- Your objective is to transform this broad healthcare concept into a scientifically responsible, technically feasible MVP that a student team can build and demonstrate within 24 hours.

## 1. Problem Reframing

- Identify the affected actors, including individuals, healthcare practitioners, and potential public health stakeholders.
- Define the current preventive health assessment workflow and identify where individuals lack accessible risk awareness.
- Distinguish delayed detection, limited health literacy, fragmented lifestyle information, and inadequate personalization as potentially separate problems.
- Separate established medical relationships from assumptions about climate, food choices, and lifestyle.
- Define which specific chronic disease or diseases can realistically be addressed within the prototype.
- Write one concise, testable problem statement.

## 2. MVP Scope

- Identify the smallest prototype that validates the workflow: questionnaire → input validation → risk estimation → contributing-factor explanation → personalized preventive recommendations.
- Define the intended user, scenario, inputs, outputs, and interactions.
- Prioritize a narrow, defensible use case instead of attempting to build a comprehensive diagnostic system for multiple diseases.
- Specify which data can be simulated, which datasets can be used, and which components can be rule-based rather than AI-powered.
- Explicitly distinguish risk awareness from medical diagnosis.

## 3. Essential Features And Technical Approach

- Define the minimum questionnaire fields, such as age, relevant medical history, lifestyle patterns, food habits, physical activity, and other justified risk factors.
- Explain which variables are clinically relevant and why.
- Assess whether a validated risk-assessment approach, interpretable baseline model, or transparent rule-based prototype is most appropriate given the 24-hour constraint.
- Explain how climate and environmental exposure can be incorporated without manufacturing unsupported medical relationships.
- Define data preprocessing, missing-value handling, risk categorization, explainability, backend APIs, frontend components, and recommendation logic.
- Identify trustworthy public datasets or established clinical references that could support the implementation.
- Do not fabricate training data, clinical thresholds, or model validation.

## 4. Measurable Success Criteria

- Define metrics for questionnaire completion, input validation, risk estimation consistency, explanation quality, recommendation relevance, and application response time.
- If machine learning is used, specify the evaluation dataset, target variable, leakage prevention, and appropriate performance measures.
- Establish thresholds before testing.
- Define how to evaluate the system without claiming clinical validity.
- Identify potential harms from false reassurance, false alarms, biased data, missing information, and inappropriate recommendations.
- Include safeguards such as uncertainty communication, medical disclaimers, and appropriate professional-care guidance.

## 5. Three-Phase Execution Roadmap

- Create exactly three sequential phases:

### Phase 1: Narrow the disease scope, validate requirements, identify trustworthy references/data, and develop the baseline risk-assessment logic.

### Phase 2: Implement questionnaire, backend assessment workflow, explanations, and personalized recommendation interface.

### Phase 3: Test representative scenarios, evaluate consistency and usability, analyze limitations, and prepare the demonstration.

- For each phase specify deliverables, owner roles, effort ranges, dependencies, acceptance criteria, and risks.
- Allocate the 24-hour window realistically.

## 6. Final Demonstration

- Design a demonstration using several clearly differentiated hypothetical user profiles.
- Show how input differences influence the assessment and explanations.
- Include at least one missing-data scenario and one case where the system communicates uncertainty.
- Specify the evidence judges should see.
- Define production limitations and the additional clinical validation, privacy, security, and regulatory work required before real-world deployment.

- OUTPUT: Deliver a rigorous, implementation-oriented MVP blueprint.
- Prioritize safety, interpretability, and credible risk communication over impressive but medically unsupported AI claims.
- Clearly label every assumption and distinguish a hackathon demonstration from a clinically validated healthcare product.

