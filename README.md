# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

## AIM

To write and evaluate prompts using Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. The generated responses are compared using different AI tools and evaluated based on reasoning, correctness, and token usage.

## SCENARIO / EXPLANATION

### Use Case: Smart Irrigation System Using IoT and Embedded Controllers

A smart irrigation system is designed to automate the watering process in agricultural fields using IoT sensors and embedded controllers. The system monitors soil moisture, temperature, and environmental conditions to provide water to crops whenever required.

The system uses soil moisture sensors to detect the water level in the soil. An embedded controller processes the sensor readings and automatically controls the water pump. IoT technology enables real-time monitoring and remote control through a mobile application.

**Main Objectives:**

- Automate the irrigation process based on soil moisture levels.
- Reduce water wastage through intelligent water management.
- Monitor soil and environmental conditions in real time.
- Enable remote monitoring and control using IoT technology.
- Improve crop growth and reduce manual labour.

## PROCEDURE

### 1. Define the Scenario and Use Case

The selected scenario is an IoT-based Smart Irrigation System. It uses sensors, embedded controllers, and communication technology to automate irrigation and improve water efficiency.

### 2. Identify Prompt Patterns for Each Design Aspect

### 1. Zero-shot Prompting

**Description:** Zero-shot prompting provides an instruction to the AI without giving any examples. The AI generates an answer based on its existing knowledge.

**Prompt:**

"Design an IoT-based smart irrigation system using soil moisture sensors and an embedded controller. Explain how it automatically controls water supply based on soil moisture levels."

**Generated Output:**

A smart irrigation system uses soil moisture sensors to measure the water content in the soil. The sensor sends readings to an embedded controller such as Arduino. When the soil moisture level falls below a predefined threshold, the controller activates the water pump. When sufficient moisture is detected, the pump is automatically switched off. IoT technology allows farmers to monitor and control the system remotely.

### 2. Few-shot Prompting

**Description:** Few-shot prompting provides a few examples before asking the AI to perform a similar task. It helps the AI understand the expected response format.

**Prompt:**

"Consider the following examples:

Example 1:
Input: Soil moisture is low.
Output: Turn ON the water pump.

Example 2:
Input: Soil moisture is sufficient.
Output: Turn OFF the water pump.

Now generate the appropriate output for the following conditions:

1. Soil is completely dry.
2. Soil has sufficient moisture.
3. Soil moisture is below the required level.
4. Soil moisture is above the required level."

**Generated Output:**

1. Turn ON the water pump.
2. Turn OFF the water pump.
3. Turn ON the water pump.
4. Turn OFF the water pump.

### 3. Chain of Thought Prompting

**Description:** Chain of Thought prompting encourages the AI to break a problem into logical steps before providing its answer.

**Prompt:**

"Analyze how an IoT-based smart irrigation system works. Explain the sequence of operations from detecting soil moisture to controlling the water pump. Include the role of sensors, the embedded controller, and IoT communication."

**Generated Output:**

1. The soil moisture sensor measures the moisture content in the soil.
2. The sensor sends the readings to the embedded controller.
3. The controller compares the readings with a predefined moisture threshold.
4. If the moisture level is low, the controller activates the water pump.
5. If the required moisture level is reached, the controller switches off the pump.
6. IoT communication sends the system information to a mobile application.
7. Farmers can monitor the irrigation process remotely.

### 4. Persona Pattern

**Description:** Persona prompting assigns a specific role or identity to the AI so that it generates responses from that professional perspective.

**Prompt:**

"Act as an IoT and Embedded Systems Engineer. Design a smart irrigation system using Arduino, soil moisture sensors, a relay module, and a water pump. Explain the working principle, components required, and advantages of the system in simple technical language."

**Generated Output:**

As an IoT and Embedded Systems Engineer, I recommend developing a smart irrigation system using the following components:

**Components Required:**

- Arduino Uno – Processes sensor readings and controls the system.
- Soil Moisture Sensor – Measures the moisture content in the soil.
- Relay Module – Controls the water pump.
- Water Pump – Supplies water to the crops.
- Wi-Fi Module – Enables remote monitoring and communication.
- Power Supply – Provides the required electrical power.

**Working Principle:**

The soil moisture sensor continuously monitors soil conditions and sends data to the Arduino. The Arduino compares the sensor value with a predefined threshold. Based on the result, the relay switches the water pump ON or OFF. The Wi-Fi module enables farmers to monitor the system remotely.

**Advantages:**

- Saves water.
- Reduces manual labour.
- Provides automatic irrigation.
- Supports remote monitoring.
- Improves irrigation efficiency.

### 5. Reverse Prompting

**Description:** Reverse prompting asks the AI to generate a suitable prompt or identify the instructions that could produce a given output.

**Prompt:**

"Consider the following output:

'A system that monitors soil moisture using sensors, processes the readings through an Arduino controller, automatically switches a water pump ON or OFF, and sends real-time information to a mobile application.'

Generate a detailed prompt that could produce this output."

**Generated Output:**

"Design an IoT-based smart irrigation system using a soil moisture sensor, Arduino controller, relay module, and water pump. Explain how the system monitors soil moisture, automatically controls water supply based on predefined thresholds, and sends real-time monitoring information to a mobile application."

### 6. Graph Prompting

**Description:** Graph prompting represents information using nodes and connections to explain the relationship and flow between different components of a system.

**Prompt:**

"Create a flowchart representing an IoT-based smart irrigation system. Include soil moisture detection, Arduino processing, moisture level comparison, pump control, and IoT-based remote monitoring."

**Generated Output:**

Soil Moisture Sensor  
↓  
Arduino Controller  
↓  
Check Soil Moisture Level  
↓  
Is Soil Moisture Low?

- YES → Relay ON → Water Pump ON
- NO → Relay OFF → Water Pump OFF

↓  
IoT Module  
↓  
Mobile Application for Remote Monitoring

### 7. Active Prompting

**Description:** Active prompting involves asking relevant questions to collect missing information and improve the accuracy of the generated response.

**Prompt:**

"Before designing an IoT-based smart irrigation system, ask me three important questions about the crop type, soil moisture requirements, and irrigation area. Based on my answers, suggest a suitable irrigation system."

**Generated Output:**

The AI chatbot asks the following questions:

1. Which type of crop are you planning to grow?
2. What is the required soil moisture level for the crop?
3. What is the total area of the agricultural field?

**Example User Responses:**

1. Tomato crop.
2. Maintain the required moisture level based on the crop's needs.
3. One acre of agricultural land.

**Final AI Response:**

Based on the provided information, an IoT-based smart irrigation system can be implemented using multiple soil moisture sensors, an embedded controller, relay modules, and water pumps. The system can monitor soil conditions at different locations and automatically supply water when required. Remote monitoring can be provided through a mobile application.

## 3. EVALUATION USING RUBRICS

The generated outputs can be compared using different AI tools such as ChatGPT, Google Gemini, and Microsoft Copilot.

The following evaluation criteria are used:

- **Reasoning:** Measures how logically and clearly the AI explains the solution.
- **Correctness:** Measures the technical accuracy and relevance of the generated response.
- **Token Usage:** Measures the amount of text or tokens required to generate the response. Lower token usage is preferred when the response remains complete and accurate.

### Evaluation Rubric

| Criteria | Excellent (3) | Good (2) | Needs Improvement (1) |
|---|---|---|---|
| Reasoning | Clear and logical explanation | Partially clear explanation | Poor or confusing explanation |
| Correctness | Technically accurate | Minor errors | Major errors |
| Token Usage | Concise and efficient | Moderate usage | Excessive or insufficient output |

### Sample Evaluation Table

| Prompt Pattern | Reasoning | Correctness | Token Usage |
|---|---|---|---|
| Zero-shot | 2 | 3 | 3 |
| Few-shot | 3 | 3 | 3 |
| Chain of Thought | 3 | 3 | 2 |
| Persona Pattern | 3 | 3 | 2 |
| Reverse Prompting | 2 | 3 | 3 |
| Graph Prompting | 3 | 3 | 3 |
| Active Prompting | 3 | 3 | 2 |

**Note:** The above scores are illustrative sample evaluations. Actual scores should be assigned after testing the same prompts in the selected AI tools. Token usage should ideally be measured using the same model and tokenizer.

## CONCLUSION

The experiment demonstrates the implementation of seven advanced prompt engineering patterns using an IoT-based smart irrigation system. Each prompting technique generates responses in a different way, helping to improve problem understanding, technical explanations, and structured output generation.

## RESULT

Thus, the prompts were successfully generated and evaluated using Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. The outputs were evaluated based on reasoning, correctness, and token usage using a rubric-based evaluation method.
