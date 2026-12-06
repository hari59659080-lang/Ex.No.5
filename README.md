# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

## AI Tools Required: 
CHATGPT

## EXPERIMENT OVERVIEW:

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

## EXPERIMENT PROCEDURE
#### Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
#### Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
#### Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.

For example:

* Technique 1 – Role Prompting
* Technique 2 – Context Prompting
* Technique 3 – Constraint Prompting
* Technique 4 – Chain of Thought Prompting

#### Run Experiments with ChatGPT:

Input the base prompt and each improved prompt into ChatGPT. Record the generated responses for comparison.

#### Evaluate Responses:

Compare the responses based on relevance, accuracy, completeness, clarity, and feasibility. Analyse how prompt structure affects the quality of the generated engineering solution.

#### Deliverables:

* A table comparing ChatGPT's responses to different prompting techniques.
* Analysis of how prompt clarity impacts the quality and accuracy of responses.
* Summary of findings with insights on selecting suitable prompting techniques.

## STUDENT SUBMISSION FORMAT:
Each student/team should submit:
* Project title and problem statement
* Selected engineering scenario
* Base prompt
* Minimum four improved prompts using different techniques
* AI-generated outputs
* Comparison/evaluation table
* Analysis and observations
* Final selected prompting technique
* Refined/final prompt
* Engineering validation

## Project Title: Explainable Tamil Financial Scam SMS Detection Using Transformer Embeddings and Vector Similarity Search

### Problem Statement:

The increasing use of mobile messaging has led to a rise in fraudulent SMS messages that attempt to trick users into sharing personal and financial information. Detecting scam messages in Tamil is challenging because of language variations, spelling differences, and mixed Tamil-English text.

The objective is to develop an explainable Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search. The system analyses SMS messages, identifies potentially fraudulent messages, and provides understandable explanations for its predictions.

### Step 1: Base Prompt (Naïve Prompt):

### Prompt:

Design a Tamil Financial Scam SMS Detection System.

### AI Output:

The AI suggests using Natural Language Processing, machine learning, and text classification techniques to identify scam SMS messages. It also suggests displaying the detection result to users.

### Step 2: Improved Prompts Using Different Techniques:

## Technique 1 – Role Prompting:

### Prompt:

Act as an NLP and Machine Learning Engineer. Design an Explainable Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search. Explain the main components required to detect fraudulent SMS messages and provide understandable reasons for the predictions.

### AI Output:

* Use a Tamil SMS dataset containing scam and legitimate messages.
* Apply text preprocessing to clean and normalize SMS messages.
* Generate text embeddings using a suitable Transformer model.
* Store and retrieve similar message embeddings using vector similarity search.
* Classify messages as scam or legitimate.
* Provide explanations using similar messages and important message characteristics.
* Display the detection result through a user-friendly interface.

## Technique 2 – Context Prompting:

### Prompt:

In India, many users receive fraudulent SMS messages related to bank accounts, UPI payments, OTPs, and fake rewards. Some messages are written in Tamil, while others contain a mixture of Tamil and English words. Design an Explainable Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search to identify suspicious messages and explain the detection results.

### AI Output:

* Collect Tamil and Tamil-English SMS messages from suitable datasets.
* Preprocess messages to handle spelling variations and mixed-language text.
* Generate contextual embeddings using Transformer models.
* Use vector similarity search to find messages with similar meanings.
* Identify suspicious messages using a classification approach.
* Display the prediction along with similar message examples.
* Provide explanations to help users understand why a message is suspicious.

## Technique 3 – Constraint Prompting:

### Prompt:

Design an Explainable Tamil Financial Scam SMS Detection System using Python, Transformer Embeddings, and FAISS for Vector Similarity Search. The solution must use open-source tools, support Tamil and Tamil-English SMS messages, and be suitable for implementation as a final-year engineering project. Explain the architecture, required libraries, processing steps, and testing methods.

### AI Output:

* Use Python for system implementation.
* Use suitable open-source Transformer models for generating text embeddings.
* Use FAISS to store and retrieve similar message vectors.
* Use Python libraries for text preprocessing and classification.
* Develop a simple interface for entering SMS messages.
* Display the predicted class and relevant similar messages.
* Test the system using accuracy, precision, recall, and F1-score.

## Technique 4 – Chain of Thought Prompting:

### Prompt:

Design an Explainable Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search. Organize the engineering solution into the following stages:

* Identify the problem and project requirements.
* Analyse the available Tamil SMS datasets.
* Design the system architecture.
* Perform Tamil SMS preprocessing.
* Generate Transformer-based text embeddings.
* Implement vector similarity search.
* Develop the scam detection and explanation process.
* Create a user interface.
* Suggest testing and evaluation methods.
* Prepare project documentation.
* Provide a structured explanation for each stage, including suitable tools and expected outputs.

### AI Output:

* Requirement analysis identifies the need for Tamil SMS classification and explainable predictions.
* Dataset analysis identifies the required scam and legitimate SMS categories.
* System architecture connects preprocessing, embedding generation, vector search, classification, and explanation modules.
* Text preprocessing prepares messages for model input.
* Transformer models generate contextual embeddings.
* FAISS retrieves similar messages based on vector similarity.
* The detection module predicts whether an SMS is scam or legitimate.
* The explanation module presents relevant similar messages and reasons for the prediction.
* A user interface accepts SMS input and displays results.
* Testing evaluates the model using classification metrics and sample messages.
* Documentation describes the project objectives, methodology, implementation, and results.

#### Prompt Chaining Demonstration:

#### Prompt 1 – Problem Identification:

#### Prompt:

What are the major challenges in detecting financial scam SMS messages written in Tamil?

### Output:

* Tamil language variations and spelling differences.
* Mixed Tamil-English messages.
* Limited availability of labelled Tamil SMS datasets.
* Similar wording in legitimate and fraudulent messages.
* Difficulty in explaining automated predictions.

↓

#### Prompt 2 – Requirement Analysis:

#### Prompt:

Based on these challenges, list the functional and non-functional requirements for an Explainable Tamil Financial Scam SMS Detection System.

### Output:

* Accept Tamil and Tamil-English SMS messages.
* Preprocess and normalize the input text.
* Generate Transformer-based embeddings.
* Retrieve similar messages using vector similarity search.
* Classify messages as scam or legitimate.
* Provide understandable explanations.
* Ensure reliable and efficient message processing.

↓

#### Prompt 3 – System Architecture:

#### Prompt:

Design the system architecture for the proposed Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search.

#### Output:

SMS Input → Text Preprocessing → Transformer Embedding Generation → FAISS Vector Search → Scam Classification → Explanation Generation → Result Display.

↓

#### Prompt 4 – Algorithm Design:

#### Prompt:

Develop an algorithm for detecting Tamil financial scam SMS messages using Transformer Embeddings and Vector Similarity Search.

#### Output:

* Start the system.
* Accept an SMS message from the user.
* Preprocess and normalize the message.
* Generate its Transformer embedding.
* Search for similar stored message embeddings using FAISS.
* Pass the relevant information to the classification process.
* Predict whether the message is scam or legitimate.
* Generate an explanation using relevant message similarities.
* Display the prediction and explanation.
* Stop the process.

↓

#### Prompt 5 – Flowchart:

#### Prompt:

Create a flowchart for the Tamil Financial Scam SMS Detection System.

#### Output:

Start → Enter SMS → Preprocess Text → Generate Embedding → Search Similar Messages → Classify SMS → Generate Explanation → Display Result → End.

↓

#### Prompt 6 – Python Code:

#### Prompt:

Generate a Python code structure for Tamil Financial Scam SMS Detection using Transformer Embeddings and FAISS.

#### Output:

* Import the required Python libraries.
* Load the Transformer model.
* Preprocess the input SMS.
* Generate text embeddings.
* Build or load the FAISS vector index.
* Retrieve similar SMS messages.
* Perform scam classification.
* Display the prediction and explanation.

↓

#### Prompt 7 – Testing:

#### Prompt:

Suggest testing methods to evaluate the Tamil Financial Scam SMS Detection System.

### Output:

* Unit Testing – Test individual preprocessing and classification modules.
* Integration Testing – Check the interaction between embedding generation, FAISS search, and classification.
* Accuracy Testing – Measure the correctness of predictions.
* Performance Testing – Measure processing time and system response.
* Functional Testing – Verify SMS input and result display.
* Explanation Testing – Check whether the generated explanations are relevant to the prediction.

↓

#### Prompt 8 – Documentation:

#### Prompt:

Generate project documentation for the Explainable Tamil Financial Scam SMS Detection System.

#### Output:

* Project introduction and problem statement.
* Existing system and proposed system.
* Requirements and system architecture.
* Dataset description and preprocessing methods.
* Transformer embedding and vector search methodology.
* Implementation details.
* Testing and evaluation results.
* Conclusion and future enhancements.

### Comparison Table:

| Prompting Technique       | Relevance (5) | Accuracy (5) | Completeness (5) | Clarity (5) | Total (20) |
| ------------------------- | ------------- | ------------ | ---------------- | ----------- | ---------- |
| Base Prompt               | 3             | 3            | 2                | 3           | 11         |
| Role Prompting            | 4             | 4            | 4                | 4           | 16         |
| Context Prompting         | 5             | 4            | 4                | 5           | 18         |
| Constraint Prompting      | 4             | 4            | 5                | 4           | 17         |
| Chain of Thought Prompting| 5             | 5            | 5                | 5           | 20         |

### Analysis and Observations:

* The base prompt generated only a general solution with limited technical details.
* Role prompting provided domain-specific suggestions related to NLP and machine learning.
* Context prompting produced a more relevant solution by considering Tamil and Tamil-English scam messages.
* Constraint prompting suggested suitable tools and technologies for practical implementation.
* Chain of Thought prompting provided a structured solution covering all major project development stages.
* Prompt clarity improved the relevance, completeness, and usefulness of AI-generated responses.
* Different prompting techniques helped approach the same engineering problem from different perspectives.

### Final Selected Prompting Technique:

#### Chain of Thought Prompting:

#### Reason:

Chain of Thought Prompting was selected because it divides the project into logical development stages, from requirement analysis to implementation, testing, and documentation. It helps generate a systematic and structured engineering solution.

### Refined Final Prompt:

Design an Explainable Tamil Financial Scam SMS Detection System using Transformer Embeddings and Vector Similarity Search.

Develop the project solution by covering the following stages:

* Problem Identification and Requirement Analysis.
* Dataset Collection and Analysis.
* Tamil SMS Text Preprocessing.
* System Architecture Design.
* Transformer Embedding Generation.
* Vector Similarity Search using FAISS.
* Scam SMS Classification.
* Explainable Prediction Generation.
* Python Implementation.
* Testing and Performance Evaluation.
* Project Documentation.

Use suitable open-source tools and Python libraries. Explain the purpose of each module, its expected input and output, and how the modules work together. Ensure that the proposed solution is suitable for a final-year engineering project.

### Engineering Validation:

* Technically feasible using Natural Language Processing and Transformer-based models.
* Python can be used for preprocessing, embedding generation, classification, and system integration.
* FAISS can be used for efficient vector similarity search.
* A suitable Tamil or multilingual Transformer model can generate contextual text embeddings.
* The system can be evaluated using accuracy, precision, recall, and F1-score.
* Similar-message retrieval can support understandable explanations, but similarity alone does not prove that a message is fraudulent.
* Actual performance must be validated using a properly labelled Tamil SMS dataset and test samples.

### Conclusion:

This experiment compared different prompting techniques for solving an engineering problem using AI. The results showed that improved prompts generated more relevant, detailed, and structured solutions than the base prompt. Among the selected techniques, Chain of Thought Prompting provided a systematic approach to project development by covering requirement analysis, architecture design, algorithm development, implementation, testing, and documentation. The experiment highlights how prompt engineering can support the development of real-world engineering projects.

### RESULT:

The different prompting techniques were applied successfully to the selected engineering problem, and their responses were compared based on relevance, accuracy, completeness, and clarity.
