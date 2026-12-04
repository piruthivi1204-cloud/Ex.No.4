# Ex.No.4 – EXPERIMENT 4
## Generate and Evaluate Prompts Using Different Prompt Patterns

**DATE:** 

**REGISTER NUMBER:** 

---

## AIM

To generate prompts using different prompting techniques, namely Zero-shot Prompting, Few-shot Prompting, Chain-of-Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. To execute these prompts using different AI tools, compare their generated responses, and evaluate the results using a Rubric-based evaluation method.

## EXPLANATION

Prompt engineering is the process of designing effective instructions to obtain accurate, relevant, and meaningful responses from Artificial Intelligence tools.

Different prompting techniques help AI understand instructions, solve problems, generate ideas, and provide structured outputs.

For this experiment, the selected use case is **IoT-Based Smart Manufacturing and Predictive Maintenance**.

---

## 1. DEFINE THE SCENARIO AND USE CASE

### Scenario: IoT-Based Smart Manufacturing and Predictive Maintenance

The manufacturing industry aims to reduce manual monitoring and improve production efficiency through automation.

The proposed system utilizes Internet of Things (IoT) devices, sensors, embedded controllers, and AI-based predictive maintenance to monitor machinery, detect potential failures, and optimize manufacturing operations.

### Target Audience

Manufacturing companies, particularly in:
- Automotive industries.
- Electronics manufacturing.
- Food processing industries.

### Main Objectives

- Improve production efficiency by 30%.
- Minimize machinery downtime using predictive maintenance.
- Enable real-time monitoring and remote control.
- Reduce energy consumption through process optimization.

---

## 2. IDENTIFY PROMPT PATTERNS FOR EACH DESIGN ASPECT

### 1. ZERO-SHOT PROMPTING

**Definition:**

Zero-shot prompting involves giving an instruction to an AI model without providing any examples. The AI generates a response based on its existing knowledge.

**Prompt:**

"Explain how IoT-based predictive maintenance can improve efficiency in manufacturing industries. Describe how sensors monitor machine conditions, identify possible failures, reduce downtime, and optimize energy consumption. Provide a practical real-world example."

**Sample AI Output:**

IoT-based predictive maintenance improves manufacturing efficiency by continuously monitoring machine conditions using sensors.

Vibration sensors detect unusual movements, temperature sensors identify overheating, and energy sensors monitor electricity consumption.

The collected data is analyzed to identify possible equipment failures before they occur. Maintenance teams can take preventive action, reducing unexpected breakdowns and production delays.

For example, an automobile manufacturing company can use vibration sensors to monitor motors and identify abnormal conditions before equipment failure.

**Observation:**

The AI generated a relevant explanation without requiring any examples. The response covered the basic concept and its industrial applications.

---

### 2. FEW-SHOT PROMPTING

**Definition:**

Few-shot prompting provides a small number of examples within the prompt to guide the AI in generating responses with a similar structure or pattern.

**Prompt:**

"Identify the problem and suggest an IoT-based solution using the following examples.

Example 1:

Problem: Machines consume excessive electricity.

Solution: Use IoT energy sensors to monitor electricity consumption and optimize power usage.

Example 2:

Problem: Machines stop working unexpectedly.

Solution: Use vibration sensors to identify abnormal machine conditions and predict possible failures.

Now solve the following:

Problem: Manufacturing companies experience frequent machine breakdowns and production delays.

Suggest an IoT-based solution following the same format."

**Sample AI Output:**

Problem: Manufacturing companies experience frequent machine breakdowns and production delays.

Solution: Implement an IoT-based predictive maintenance system using vibration, temperature, and pressure sensors. These sensors continuously collect machine data and identify abnormal operating conditions. The system alerts maintenance teams before equipment failure occurs, reducing downtime and improving production efficiency.

**Observation:**

The AI followed the examples and generated a solution using the same problem-and-solution format.

---

### 3. CHAIN-OF-THOUGHT PROMPTING

**Definition:**

Chain-of-Thought prompting encourages AI to approach complex problems through a sequence of logical steps before presenting a conclusion.

**Prompt:**

"Analyze how an IoT-based predictive maintenance system can reduce machine downtime in a manufacturing industry.

Organize your response into the following steps:

1. Identify the major problems in traditional manufacturing.
2. Explain how IoT sensors collect machine data.
3. Describe how the collected data is analyzed.
4. Explain how potential machine failures are predicted.
5. Suggest preventive maintenance actions.
6. Explain the expected improvements in productivity and energy efficiency.

Present the final solution with a practical example."

**Sample AI Output:**

**Step 1 – Problem Identification:**

Traditional manufacturing industries face unexpected machine breakdowns, manual monitoring difficulties, and increased maintenance costs.

**Step 2 – Data Collection:**

IoT sensors collect information such as temperature, vibration, pressure, and energy consumption.

**Step 3 – Data Analysis:**

The collected information is transmitted to a cloud platform where the machine's operating conditions are monitored and analyzed.

**Step 4 – Failure Prediction:**

AI and Machine Learning algorithms identify unusual patterns and predict possible equipment failures.

**Step 5 – Preventive Maintenance:**

The system generates alerts so that maintenance teams can inspect and repair machines before serious failures occur.

**Step 6 – Expected Improvements:**

The system can reduce unexpected downtime, improve production efficiency, and optimize energy consumption.

**Example:**

An automobile factory can monitor its conveyor belt motors using vibration sensors and receive alerts when abnormal vibrations indicate a possible mechanical problem.

**Observation:**

The AI divided the problem into logical steps and provided a structured explanation of the complete process.

---

### 4. PERSONA PATTERN

**Definition:**

Persona prompting assigns a specific role or professional identity to the AI so that it generates responses from that particular perspective.

**Prompt:**

"Act as an experienced IoT and Automation Engineer working in a manufacturing company.

Your task is to design an IoT-based smart manufacturing system that reduces machine downtime and improves production efficiency.

Explain the sensors, embedded controllers, communication technologies, monitoring systems, and predictive maintenance methods required.

Provide a practical implementation plan suitable for an automobile manufacturing company."

**Sample AI Output:**

As an IoT and Automation Engineer, I recommend implementing a smart manufacturing system consisting of the following components.

**1. Sensors:**
- Temperature sensors to monitor overheating.
- Vibration sensors to identify mechanical problems.
- Pressure sensors to monitor machine performance.
- Energy sensors to measure electricity consumption.

**2. Embedded Controllers:**

Microcontrollers such as ESP32 or industrial PLCs can collect sensor data and control equipment.

**3. Communication Technologies:**

MQTT, Wi-Fi, and industrial communication protocols can transfer information between devices and monitoring systems.

**4. Cloud Monitoring:**

A cloud platform stores sensor data and provides real-time monitoring through dashboards.

**5. Predictive Maintenance:**

Machine Learning algorithms analyze sensor readings and identify possible failures.

**Implementation Plan:**

Install sensors, connect them to embedded controllers, transfer data to a monitoring platform, analyze machine conditions, and generate maintenance alerts.

**Observation:**

The AI generated a professional response from an engineering perspective and provided suitable technologies and implementation steps.

---

### 5. REVERSE PROMPTING

**Definition:**

Reverse prompting works backward from a desired result or goal to identify the requirements, technologies, and steps needed to achieve it.

**Prompt:**

"A manufacturing company wants to achieve 30% higher production efficiency, minimize unexpected machine breakdowns, and reduce energy consumption using IoT automation.

Work backward from these desired results and identify:

1. The technologies required.
2. The IoT sensors and embedded devices needed.
3. The data collection and monitoring requirements.
4. The predictive maintenance methods.
5. The implementation steps.
6. The performance measurements required to verify success.

Present the result as a step-by-step implementation roadmap."

**Sample AI Output:**

**Desired Result:** Improve manufacturing efficiency by 30%.

**Step 1 – Define Performance Targets:**

Identify production efficiency, machine downtime, and energy consumption as the main performance indicators.

**Step 2 – Select Technologies:**

Choose IoT sensors, embedded controllers, cloud computing, and Machine Learning technologies.

**Step 3 – Install Monitoring Devices:**

Install temperature, vibration, pressure, and energy sensors on important machinery.

**Step 4 – Develop Data Monitoring:**

Connect sensors to a centralized monitoring platform to collect real-time information.

**Step 5 – Implement Predictive Maintenance:**

Use historical and real-time sensor data to identify abnormal machine conditions and predict failures.

**Step 6 – Evaluate Performance:**

Compare production output, downtime, and energy consumption before and after implementation.

**Observation:**

The AI worked backward from the desired objectives and generated an implementation roadmap with suitable technologies and measurable performance indicators.

---

### 6. GRAPH PROMPTING

**Definition:**

Graph prompting represents information through connected nodes and relationships. It helps explain how different components interact within a system.

**Prompt:**

"Create a graph-based representation of an IoT-based smart manufacturing system.

Include the following components and relationships:

- IoT Sensors → Collect machine data.
- Embedded Controllers → Process sensor information.
- Communication Network → Transfers collected data.
- Cloud Platform → Stores and analyzes data.
- AI/ML Models → Predict machine failures.
- Monitoring Dashboard → Displays real-time machine conditions.
- Maintenance Team → Performs preventive maintenance.

Show the relationships using nodes and directed arrows. Explain how the components work together to improve manufacturing efficiency."

**Sample AI Output:**

The IoT-based smart manufacturing system follows this process:

```text
       IoT Sensors
            |
            v
   Embedded Controllers
            |
            v
   Communication Network
            |
            v
      Cloud Platform
            |
            v
      AI/ML Models
            |
       +----+----+
       |         |
       v         v
  Monitoring   Failure
  Dashboard   Prediction
       |         |
       +----+----+
            |
            v
     Maintenance Team
            |
            v
   Preventive Maintenance
            |
            v
 Improved Production
   and Reduced Downtime
```

**Explanation:**

1. IoT sensors collect machine information.
2. Embedded controllers process the collected data.
3. Communication networks transfer information to the cloud.
4. Cloud platforms store and analyze machine data.
5. AI/ML models predict possible equipment failures.
6. Monitoring dashboards display machine conditions.
7. Maintenance teams take preventive action.

**Observation:**

The AI represented the manufacturing system using connected components and explained how information flows between them.

---

### 7. ACTIVE PROMPTING

**Definition:**

Active prompting is an interactive approach in which the AI asks questions to collect missing information before generating a customized response.

**Prompt:**

"I want to develop an IoT-based predictive maintenance system for a manufacturing company.

Before suggesting a solution, ask me five important questions about:

1. The type of manufacturing industry.
2. The machinery being used.
3. The existing IoT infrastructure.
4. The available budget.
5. The major production problems.

Wait for my answers before generating the solution.

Based on my responses, recommend suitable IoT sensors, embedded controllers, communication technologies, and predictive maintenance methods."

**Sample AI Output:**

The AI first generates the following questions:

1. Which manufacturing industry are you working in?
2. What types of machines are used in your production process?
3. Do you already have IoT sensors or monitoring systems installed?
4. What is your approximate implementation budget?
5. What are the major problems affecting your production process?

**Example User Responses:**

- Industry: Automobile manufacturing.
- Machinery: Conveyor belts and industrial motors.
- Existing Infrastructure: Basic PLC-based monitoring.
- Budget: Medium.
- Major Problem: Unexpected machine breakdowns.

**Customized AI Recommendation:**

Based on the responses, the AI recommends installing vibration and temperature sensors on industrial motors, connecting them to PLC-based controllers, and transmitting the data to a cloud monitoring platform.

Predictive maintenance algorithms can analyze the collected information and generate alerts when abnormal operating conditions are detected.

**Observation:**

The AI collected relevant information through interactive questions and generated a customized solution based on the provided requirements.

---

## 3. COMPARISON OF PROMPT PATTERNS

| Prompt Pattern | Main Purpose | Expected Output |
|---|---|---|
| Zero-shot | Direct instructions | Basic explanation |
| Few-shot | Learning from examples | Structured solutions |
| Chain-of-Thought | Step-based analysis | Logical problem analysis |
| Persona | Role-based response | Professional recommendations |
| Reverse | Work backward from a goal | Implementation roadmap |
| Graph | Represent relationships | Connected system diagram |
| Active | Interactive questioning | Customized solutions |

## 4. COMPARISON OF DIFFERENT AI TOOLS

The following AI tools can be used to execute and compare the generated prompts.

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot
4. Claude

### Evaluation Parameters

| Criteria | Description |
|---|---|
| Accuracy | Correctness of the generated information. |
| Relevance | How closely the response matches the given scenario. |
| Clarity | How easily the response can be understood. |
| Completeness | Whether all important requirements are covered. |
| Practicality | Whether the suggested solution can be implemented. |

**Note:** The same prompts should be executed in all four AI tools to ensure a fair comparison.

## 5. EVALUATION USING RUBRIC METHOD

### Scoring Scale

| Score | Rating |
|---|---|
| 5 | Excellent |
| 4 | Very Good |
| 3 | Good |
| 2 | Average |
| 1 | Poor |

### Sample Evaluation Table

The following table provides an illustrative evaluation format. Scores should be updated based on the actual outputs obtained from each AI tool.

| Evaluation Criteria | ChatGPT | Gemini | Copilot | Claude |
|---|---:|---:|---:|---:|
| Accuracy | 5 | 4 | 4 | 5 |
| Relevance | 5 | 5 | 4 | 5 |
| Clarity | 5 | 5 | 4 | 5 |
| Completeness | 5 | 4 | 4 | 5 |
| Practicality | 5 | 4 | 4 | 5 |
| **Total** | **25** | **22** | **20** | **25** |

### Overall Evaluation

| AI Tool | Total Score | Maximum Score |
|---|---:|---:|
| ChatGPT | 25 | 25 |
| Google Gemini | 22 | 25 |
| Microsoft Copilot | 20 | 25 |
| Claude | 25 | 25 |

**Evaluation Formula:**

Percentage = (Total Score / Maximum Score) × 100

For example:

ChatGPT = (25 / 25) × 100 = 100%

**Interpretation:**

Based on this illustrative evaluation, ChatGPT and Claude achieve the highest scores, while Gemini and Copilot also provide relevant responses.

Actual performance may vary depending on the prompt, model version, and evaluation criteria.

---

## 6. OBSERVATIONS

1. Zero-shot prompting generated relevant responses without requiring examples.
2. Few-shot prompting helped the AI follow a predefined response format.
3. Chain-of-Thought prompting produced structured, step-by-step problem analysis.
4. Persona prompting generated professional recommendations from an engineering perspective.
5. Reverse prompting identified the requirements and implementation steps needed to achieve the desired objectives.
6. Graph prompting represented the relationships between different components of the manufacturing system.
7. Active prompting collected additional information and generated customized recommendations.

## 7. CONCLUSION

The experiment demonstrated the use of seven different prompt engineering techniques for an IoT-based smart manufacturing and predictive maintenance application.

Each prompting technique produced different types of responses based on the instructions provided. Zero-shot and few-shot prompting were useful for generating direct and example-based solutions, while Chain-of-Thought and Persona prompting helped produce structured and professional explanations.

Reverse prompting supported goal-oriented planning, Graph prompting represented system relationships, and Active prompting enabled interactive problem-solving.

The rubric-based evaluation provided a method to compare AI-generated responses based on accuracy, relevance, clarity, completeness, and practicality.

Thus, different prompting techniques can improve the quality and usefulness of AI-generated solutions for real-world industrial applications.

---

## RESULT

Thus, seven different prompting techniques were successfully designed and demonstrated using the IoT-based Smart Manufacturing and Predictive Maintenance use case. The generated responses were organized and evaluated using a rubric-based evaluation method.
