# ![Instructor Guide](../_assets/instructor-guide.png)

## Session 15: Review Session + Capstone Workshop

### Course Overview
This session is a critical pivot point. It transitions students from learning individual concepts to integrating them into a cohesive product. The focus is on the **Applied AI Capstone**, where learners design and deliver an end-to-end solution.

### Learning Objectives
By the end of this session, students will:
* Formulate an AI project plan.
* Develop a functional AI solution using Python, PyTorch, Hugging Face, LangChain, and vector databases.
* Evaluate the solution’s performance, cost, security risks, and ethical implications.

### Preparation Checklist
* **Review:** The `UniShop` solution code in the instructor repository.
* **Verify:** That the `capstone_data.zip` (containing images and policy text) is available to students.
* **Tech Check:** Ensure students have access to GPU runtimes (Colab) for the PyTorch portion.

---

### Session Flow & Facilitation

#### 1. Introduction & Overview (15 mins)
* **Goal:** Set the stage. This is about *integration*.
* **Discussion:** Briefly review the "UniShop" business case. Remind them that in the real world, models don't live in isolation—they live in pipelines.
* **Visual Aid:** Use the **End-to-End AI Architecture Diagram** to show how the Router, Vision Model, and RAG system interact.

#### 2. Planning Phase (15 mins)
* **Activity:** Have students sketch their specific class structure.
* **Prompt:** "What inputs does your `Agent` class need? What does it return?"
* **Key Concept:** Modular design. The Vision model should be a separate method/class from the RAG system.

#### 3. Lab: Applied AI Capstone (60 mins)
* **Focus:** This is the core "build" time.
* **Segment 1: Vision (20 mins):**
    * If students struggle with training time, encourage them to use a pre-trained ResNet18 and just write the *inference* code (loading the image and predicting).
* **Segment 2: NLP/RAG (40 mins):**
    * This is often the trickiest part due to library versions.
    * **Common Issue:** Vector Database persistence.
    * **Solution:** Suggest using `Chroma` or `FAISS` in-memory for the workshop demo to avoid file-lock issues.
    * **Differentiation:** Advanced students can try adding "Memory" to the chain so the bot remembers previous questions.

#### 4. Evaluation & Responsible AI (20 mins)
* **Goal:** Move beyond "it runs" to "it is good."
* **Discussion:** Ask students to calculate the cost of their model.
    * *Example:* "If you use GPT-4 for the RAG part, and you have 10,000 queries a day, how much does that cost?"
* **Ethics:** Discuss what happens if the Vision model misclassifies a culturally significant item.

#### 5. Wrap-Up (10 mins)
* **Check-in:** How far did everyone get?
* **Homework:** Finish the integration and prepare the final presentation for Session 16.
* **Final Output:** They must communicate the solution effectively through a demo and presentation that explains the problem, methodology, results, and responsible AI considerations.

---

### Solution Code & Assets
* **Starter Code:** `capstone_starter.ipynb` (Includes imports and empty class structures).
* **Solution Code:** `capstone_complete_solution.ipynb` (Fully working pipeline).
* **Data:** `unishop_policy.txt`, `fashion_mnist_sample_images/`.