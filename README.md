

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Name: THEJESWARAN M
## Register Number: 212223240168

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 
ChatGPT (primary tool)
Optional for comparison: Google Gemini, Claude, Microsoft Copilot

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

# Experiment Procedure
Select the engineering problem from the 3rd-year or final-year project.
Write the base prompt: a simple prompt describing the problem without advanced techniques.
Apply at least four different prompting techniques to the same problem.
Run the experiments with ChatGPT: enter the naïve prompt and the basic (improved) prompt for each scenario and record every response.
Evaluate the responses: compare naïve vs basic prompts on quality, accuracy and depth.
Analyse: does ChatGPT consistently give better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Select the final technique, write a refined prompt, and validate the result from an engineering point of view.

#**STUDENT SUBMISSION FORMAT**

## 1. Project title
Smart Campus Navigation System Using A Search Algorithm and IoT-Based Crowd Monitoring*

## 2. Problem statement
In large educational institutions, students, staff and visitors may find it difficult to locate classrooms, laboratories, departments and other facilities. Traditional navigation methods do not provide optimized routes or real-time information about crowded areas.

The proposed Smart Campus Navigation System aims to provide the shortest possible route between campus locations using the A* search algorithm. It also considers IoT-based people-counting data to identify crowded areas and help users choose alternative routes.

## 3. Base prompt (Naïve Prompt)
This is the simplest prompt without additional instructions.
Suggest a method to develop a smart campus navigation system using the A* search algorithm and IoT-based crowd monitoring.




### 4. Improved prompts using different prompting techniques
Use the following four techniques to solve exactly the same engineering problem.
Technique 1 – Role-Based Prompting
Give the AI a specific professional role.
Act as an experienced software engineer specializing in Artificial Intelligence, IoT and pathfinding algorithms.

I am developing a Smart Campus Navigation System that helps students and visitors navigate between different buildings within a college campus.

The system should use the A* search algorithm to calculate the shortest route and IoT-based people-counting sensors to identify crowded locations.

Explain how to design and implement this system. Include:
1. System architecture.
2. Technologies and tools required.
3. Working principle of the A* algorithm.
4. Integration of IoT-based crowd monitoring.
5. Database requirements.
6. Implementation steps.
7. Possible challenges and solutions.
Provide a practical solution suitable for a third-year engineering student.




### Technique 2 – Step-by-Step Prompting
Ask the AI to divide the solution into logical steps.
I want to develop a Smart Campus Navigation System using the A* search algorithm and IoT-based crowd monitoring.

Explain the development process step by step.

Step 1: Identify the system requirements.

Step 2: Design the campus map using nodes and edges.

Step 3: Implement the A* search algorithm to find the shortest path.

Step 4: Integrate IoT sensors to collect real-time people-counting information.

Step 5: Identify crowded areas and calculate alternative routes.

Step 6: Develop a user interface for displaying navigation routes.

Step 7: Test the system using different starting points and destinations.

For every step, explain the required technologies, implementation process and expected output. Keep the explanation beginner-friendly and technically accurate.




### Technique 3 – Constraint-Based Prompting
Give the AI specific limitations and requirements.
Design a Smart Campus Navigation System using the A* search algorithm and IoT-based crowd monitoring.

Follow these constraints:
1. The project must be suitable for a third-year engineering student.
2. Use Python as the primary programming language.
3. Use Flask or FastAPI for backend development.
4. Use HTML, CSS and JavaScript for the frontend.
5. Use A* for shortest-path calculation.
6. Simulate IoT sensor data if physical sensors are unavailable.
7. Use a database to store campus locations and crowd information.
8. Keep the implementation affordable and suitable for a college-level project.
9. Avoid unnecessary complex technologies.
Provide the system architecture, technology stack, algorithm explanation, implementation steps, expected results and limitations.




### Technique 4 – Contextual / Detailed Prompting
Provide detailed background information and explain the expected outcome.
I am a third-year Artificial Intelligence and Machine Learning engineering student working on a project called Smart Campus Navigation System.

Problem: Students and visitors often struggle to locate buildings and facilities in a large college campus. They may also encounter crowded pathways, resulting in delays.

Proposed solution:
- Represent the campus as a graph containing buildings and pathways.
- Apply the A* search algorithm to find an efficient route.
- Collect people-counting information using IoT sensors.
- Identify crowded pathways.
- Suggest alternative routes when possible.
- Display the recommended route through a web-based interface.
Help me convert this idea into a practical engineering project.

Explain:
1. How to represent the campus map.
2. How to calculate the shortest route.
3. How to integrate crowd information into route selection.
4. How to design the complete software architecture.
5. What datasets or simulated data are required.
6. How to test and evaluate the system.
7. What makes this project useful in a real college environment.
Include technical explanations, examples and possible implementation approaches.

## 5. Comparison and evaluation table
After running all five prompts in ChatGPT, evaluate their actual responses using this table.
<img width="952" height="287" alt="image" src="https://github.com/user-attachments/assets/5a6762d0-873a-4b3e-b2a8-aa529c012256" />

# 6. Analysis and observations
Use these points after comparing the generated outputs.
1. Naïve prompting generally produces a basic overview but may lack technical details.
2. Role-based prompting provides answers from a specific professional perspective.
3. Step-by-step prompting organizes the development process into manageable stages.
4. Constraint-based prompting generates solutions that follow specified technical and budget limitations.
5. Contextual prompting provides more relevant and detailed solutions because it includes project background and requirements.
7. Final selected prompting technique
Suggested selection
 Contextual Prompting

Contextual prompting is a suitable choice because it provides the AI with the project background, actual engineering problem, proposed solution and expected requirements. This helps generate more relevant and practically useful implementation suggestions.

# 8. Engineering validation
Before accepting the AI-generated solution, validate it using:
- Algorithm validation: Check whether A* finds a valid shortest path on a known campus graph.
- Crowd monitoring validation: Test with different simulated people-count values.
- Route validation: Verify whether crowded pathways are avoided when a feasible alternative exists.
- Performance validation: Measure route calculation time.
- Practical validation: Check whether the proposed technologies can be implemented within the available college project resources.

# **Conclusion**:
This experiment successfully compared different prompting techniques, including naïve prompting, role-based prompting, step-by-step prompting, constraint-based prompting and contextual prompting, using the Smart Campus Navigation System as an engineering problem.

The results demonstrate that the quality, accuracy and depth of AI-generated responses depend significantly on how clearly the problem and requirements are presented. Naïve prompting provided basic suggestions, whereas improved prompting techniques generated more structured, detailed and practical solutions.

Among the techniques evaluated, contextual prompting was found to be the most suitable for this project because it provided better project-specific guidance, implementation details and technical considerations.

Thus, the experiment concludes that effective prompt engineering helps improve AI-generated solutions and makes AI tools more useful for solving real-world engineering problems.

# OUTPUT
Responses for the base prompt and the five improved prompts were generated in ChatGPT, recorded, and scored using the rubric. The comparison tables above summarise the results.

# RESULT: 
The prompts for the above problem were executed successfully, and the prompting techniques were compared and evaluated.
