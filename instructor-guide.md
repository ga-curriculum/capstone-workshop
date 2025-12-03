# Instructor Guide

## Final Pitch

### Overview

Showcase your full Applied AI and Deep Learning skill set through a capstone project and presentation that demonstrates AI and Deep Learning product integration.

### Learning objectives

  - Formulate an AI project plan by defining a real-world problem, selecting an appropriate modeling approach, and outlining tools from the course.
  - Develop a functional AI solution using Python, PyTorch, Hugging Face, LangChain, and vector databases.
  - Evaluate the solution’s performance, cost, security risks, and ethical implications using established metrics and frameworks.

-----

## Preparation Checklist
* **Review:** The `UniShop` solution code in the instructor repository.
* **Verify:** That the `capstone_data.zip` (containing images and policy text) is available to students.
* **Tech Check:** Ensure students have access to GPU runtimes (Colab) for the PyTorch portion.

---

## Session Flow & Facilitation

### 1. Introduction & Overview (15 mins)
* **Goal:** Set the stage. This is about *integration*.
* **Discussion:** Briefly review the "UniShop" business case. Remind them that in the real world, models don't live in isolation—they live in pipelines.
* **Visual Aid:** Use the **End-to-End AI Architecture Diagram** to show how the Router, Vision Model, and RAG system interact.

### 2. Planning Phase (15 mins)
* **Activity:** Have students sketch their specific class structure.
* **Discussion:** "What inputs does your `Agent` class need? What does it return?"
* **Key Concept:** Modular design. The Vision model should be a separate method/class from the RAG system.

### 3. Lab: Applied AI Capstone (60 mins)
* **Focus:** This is the core "build" time.
* **Segment 1: Vision (20 mins):**
    * If students struggle with training time, encourage them to use a pre-trained ResNet18 and just write the *inference* code (loading the image and predicting).
* **Segment 2: NLP/RAG (40 mins):**
    * This is often the trickiest part due to library versions.
    * **Common Issue:** Vector Database persistence.
    * **Solution:** Suggest using `Chroma` or `FAISS` in-memory for the workshop demo to avoid file-lock issues.
    * **Differentiation:** Advanced students can try adding "Memory" to the chain so the bot remembers previous questions.

### 4. Evaluation & Responsible AI (20 mins)
* **Goal:** Move beyond "it runs" to "it is good."
* **Discussion:** Ask students to calculate the cost of their model.
    * *Example:* "If you use GPT-4 for the RAG part, and you have 10,000 queries a day, how much does that cost?"
* **Ethics:** Discuss what happens if the Vision model misclassifies a culturally significant item.

### 5. Wrap-Up (10 mins)
* **Check-in:** How far did everyone get?
* **Homework:** Finish the integration and prepare the final presentation for Session 16.
* **Final Output:** They must communicate the solution effectively through a demo and presentation that explains the problem, methodology, results, and responsible AI considerations.

---

## Customization opportunities

GA supports instructor autonomy\! Take note of areas of flexibility below.

**Exercises, Activities, Homework**

  * Adjust to fit your approach, while meeting objectives for this class.
  * Before adjusting, check against class objectives.
  * Don’t recreate the lesson. Send a product intake request to suggest any drastic changes, overhaul or replacement of content.
  * You are free to consider how to deliver the activity, such as changing a class discussion to a breakout of partners or groups.

**Case Studies**

  * Add case studies from your own experience or resources.

**Additional Resources**

  * Call out the additional resources at the end of the lesson for students that want to dig deeper
  * Also leverage some of the resources for group discussion or activities

---

## Where We’ve Been 

- Foundations in Python and Git for AI
- Core Concepts of Machine Learning
- Neural Networks: Concepts and Evolution
- Deep Learning Toolkits in Practice
- Building Neural Nets
- Neural Net Architectures
- Model Training, Optimization, and Regularization
- **Project #1: Image Classifier**
- Foundations of Modern NLP
- NLP Pipelines
- Introduction to Transformers
- Evaluating NLP Models
- **PROJECT #2: Smart Review Analyzer**
- Responsible AI and Model Deployment
- Fundamentals of Prompting and Chaining
- Vector Databases and QA

### **Final Pitch - Capstone Project**  
This course includes the following topics leading up to the final capstone project. . .

### **Where we’re at:**

🥳 🎉
Celebrate with the students for making it this far, to the end of the course and the red bar at the bottom of the page. Inform that all of the content they have studied so far is to help them with their final pitch and next steps.


---

## Solution Code & Assets
* **Starter Code:** `capstone_starter.ipynb` (Includes imports and empty class structures).
* **Solution Code:** `capstone_complete_solution.ipynb` (Fully working pipeline).
* **Data:** `unishop_policy.txt`, `fashion_mnist_sample_images/`.