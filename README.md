# Applied AI Capstone: End-to-End Solution Workshop

**Session Time:** 120 minutes

---
## Table of Contents

1. Workshop Overview
2. Project Scoping & Planning
3. Architecture Design
4. Lab: Applied AI Capstone - End-to-End Solution
5. Evaluation & Responsible AI
6. Wrap-Up and Next Steps

---

## Learning Objectives

Upon completion of this session, participants will be able to:

* **Formulate** an AI project plan by defining a real-world problem, selecting an appropriate modeling approach, and outlining tools from the course.
* **Develop** a functional AI solution using Python, PyTorch, Hugging Face, LangChain, and vector databases.
* **Evaluate** the solution’s performance, cost, security risks, and ethical implications using established metrics and frameworks.

---

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Introduction** | Review of Course Concepts & Project Goals | 15 |
| **Planning** | Scoping the Problem & Selecting Architecture | 15 |
| **Practical Lab** | **Lab: Applied AI Capstone** (Development Phase) | 60 |
| **Evaluation** | Frameworks for Performance, Cost, and Ethics | 20 |
| **Conclusion** | Wrap-Up and Preparation for Final Presentation | 10 |
| **Total** | | **120 minutes** |

---

## 1. Workshop Overview

In this workshop, learners will review all content that has been covered and work on their capstone project. The capstone project is focused on designing and delivering an end-to-end AI solution using the tools covered throughout the course.

This is not just a coding exercise; it is an integration challenge. You will combine the three pillars of this specialization:
1.  **Deep Learning:** Computer Vision with PyTorch.
2.  **NLP:** Sentiment Analysis and Summarization with Transformers.
3.  **AI Engineering:** Retrieval Augmented Generation (RAG) with LangChain and Vector Stores.

---

## 2. Project Scoping & Planning

**Learning objective:** Formulate an AI project plan by defining a real-world problem, selecting an appropriate modeling approach, and outlining tools from the course.

Before writing code, we must define the "Why" and the "How."

### The "UniShop" Scenario
For this workshop, we will focus on a unified business case: **The UniShop Smart Assistant**.
* **The Problem:** Customer support is overwhelmed by image-based queries ("What product is this?") and policy questions ("Can I return this?").
* **The Goal:** Build a multi-modal agent that classifies images, analyzes customer sentiment, and answers policy questions.

### Tool Selection
We will utilize the stack we have built over the last 8 weeks:

| Component | Task | Tool/Library |
| :--- | :--- | :--- |
| **Vision** | Classify product images | **PyTorch** (CNNs) |
| **NLP** | Summarize reviews & Sentiment | **Hugging Face** Transformers |
| **RAG** | Answer policy questions | **LangChain** & **Vector Database** |
| **Orchestration** | Glue the components together | **Python** Classes |

---

## 3. Architecture Design

A successful AI solution requires a clear data flow. We will build a pipeline where the user's input determines which model is activated.



**The Workflow:**
1.  **Input Router:** Determines if the input is an Image or Text.
2.  **Visual Branch:** If Image → Pass to PyTorch CNN → Return Product Class.
3.  **Text Branch:** If Text → Pass to LangChain Agent → Query Vector DB → Return Answer.

---

## 4. Lab: Applied AI Capstone – End-to-End Solution

**Learning objective:** Develop a functional AI solution using Python, PyTorch, Hugging Face, LangChain, and vector databases.

In this lab, you will implement the core components of the UniShop Assistant.

### Part A: Computer Vision (PyTorch)
We will begin by integrating a Convolutional Neural Network (CNN). You may use a pre-trained ResNet or build a custom CNN trained on FashionMNIST.


```mermaid
title Classic CNN Architecture for FashionMNIST

Input Preprocessing [icon: sliders]

// Feature Extraction group
Feature Extraction [icon: filter] {
  Conv1 [icon: layers, label: "Conv Layer 1"]
  Activation1 [icon: activity, label: "ReLU 1"]
  Pool1 [icon: droplet, label: "Pooling 1"]
  Conv2 [icon: layers, label: "Conv Layer 2"]
  Activation2 [icon: activity, label: "ReLU 2"]
  Pool2 [icon: droplet, label: "Pooling 2"]
}

// Classification group
Classification [icon: list] {
  Flatten [icon: align-justify]
  FC1 [icon: cpu, label: "Fully Connected 1"]
  Activation3 [icon: activity, label: "ReLU 3"]
  FC2 [icon: cpu, label: "Fully Connected 2"]
  Output [icon: bar-chart-2, label: "Softmax Output"]
}

Loss and Backpropagation [icon: repeat, label: "Loss & Backprop"]

// Connections: left to right data flow
Input Preprocessing > Conv1
Conv1 > Activation1
Activation1 > Pool1
Pool1 > Conv2
Conv2 > Activation2
Activation2 > Pool2
Pool2 > Flatten
Flatten > FC1
FC1 > Activation3
Activation3 > FC2
FC2 > Output
Output > Loss and Backpropagation

// Backpropagation feedback to trainable layers
Loss and Backpropagation --> Conv1: backprop
Loss and Backpropagation --> Conv2: backprop
```


**Key Steps:**
1.  Define your `ProductClassifier` class in Python.
2.  Implement the `predict(image_path)` method.
3.  Ensure the output maps to specific product categories (e.g., "Shoe", "Bag", "Shirt").

### Part B: NLP & Insights (Hugging Face)
Once a product is identified, we need to generate business insights.

**Key Steps:**
1.  Load a Summarization pipeline: `pipeline("summarization")`.
2.  Simulate retrieving reviews for the identified product category.
3.  Generate a summary of user feedback.

### Part C: The Knowledge Base (RAG)
Finally, we handle the policy questions using Retrieval Augmented Generation.



[Image of Retrieval Augmented Generation RAG workflow]


**Key Steps:**
1.  **Ingest:** Load the `unishop_policy.txt` document.
2.  **Split & Embed:** Chunk the text and create embeddings.
3.  **Store:** Save into a Vector Database (e.g., ChromaDB).
4.  **Retrieve:** Create a Chain that retrieves context and answers user queries.

---

## 5. Evaluation & Responsible AI

**Learning objective:** Evaluate the solution’s performance, cost, security risks, and ethical implications using established metrics and frameworks.

Building the model is only half the battle. You must now evaluate it.

### Performance Metrics
* **Vision:** Accuracy, Precision, Recall.
* **RAG:** Faithfulness (Did the answer come from the doc?), Answer Relevance.

### Cost Estimation
* **Inference Costs:** How much does it cost to run the LLM per 1,000 tokens?
* **Latency:** How long does the user wait for a response?

### Ethical & Security Framework
* **Bias:** Does the vision model perform equally well on images from different cultures or lighting conditions?
* **Prompt Injection:** Can a user trick the RAG system into ignoring the policy?
* **Hallucination:** Does the bot invent return policies that don't exist?

**Discussion:**
Review your UniShop Agent. Identify one potential **security risk** (e.g., data leakage) and one **ethical risk** (e.g., bias in product recognition). How would you mitigate these in a production environment?

---

## 6. Wrap-Up and Reflection

**Instructor Notes:**
1.  Review the requirements for the final presentation.
2.  Ensure every student has a working GitHub repository for their capstone.

**Next Steps:**
* Finalize your code.
* Prepare your slide deck explaining the problem, methodology, and results.
* **Final Presentation:** You will demo your solution in the next session!

---

## Resources
- [PyTorch Documentation](https://pytorch.org/)
- [LangChain RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/)
- [Hugging Face Model Hub](https://huggingface.co/models)
- [Responsible AI Toolkit](https://www.tensorflow.org/responsible_ai)