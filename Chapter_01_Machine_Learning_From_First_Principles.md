
# Machine Learning From First Principles
## Chapter 1 — Why Does a Computer Need to Learn?

> **One Sentence Rule**
>
> Machine Learning is the process of automatically finding the best parameters (weights) that minimize prediction error.

---

# 🎯 Learning Objectives

By the end of this chapter you should be able to answer:

- What is Machine Learning?
- What is a feature?
- What is a prediction?
- What is a weight?
- Why do we need a loss function?
- Why does a computer need gradient descent?

---

# 🧩 The Problem

Imagine you're building **Edutrak**.

A teacher asks:

> "Can your software predict a student's marks from the number of hours they studied?"

Our dataset is:

| Student | Study Hours (x) | Marks (y) |
|---------|----------------:|----------:|
| A | 1 | 2 |
| B | 2 | 4 |
| C | 3 | 6 |

---

# 🤔 Think Before Reading

How would **you** write a formula that predicts marks?

Don't think about ML yet.

Just think like a programmer.

---

# 💡 Our First Model

We choose a very simple model.

ŷ = w × x

Where:

- x = Study Hours (feature)
- ŷ = Predicted Marks
- w = Weight (the slope)

The only thing we don't know is **w**.

Our entire learning process is about discovering the best value for this one number.

---

# 📦 Mental Model

```
Study Hours
      │
      ▼
Multiply by Weight
      │
      ▼
Predicted Marks
```

The weight controls everything.

---

# 📖 Story — The Doctor

Imagine a doctor trying to find the correct medicine dosage.

| Machine Learning | Doctor |
|------------------|---------|
| Weight | Medicine dosage |
| Loss | Patient pain |
| Training | Treatment |

The doctor doesn't know the perfect dosage.

So what does the doctor do?

1. Give a tiny increase.
2. Observe the patient.
3. Decide what to do next.

Machine Learning does exactly the same thing.

---

# 🧮 Step 1 — Make Predictions

Start with:

w = 0

Model:

ŷ = wx

Predictions:

| Student | Prediction |
|---------|-----------:|
| A | 0 |
| B | 0 |
| C | 0 |

---

# 🧮 Step 2 — Calculate Error

Formula

Error = Prediction − Actual

| Student | Error |
|---------|------:|
| A | -2 |
| B | -4 |
| C | -6 |

---

# 🧮 Step 3 — Calculate Loss

We use Mean Squared Error (MSE).

MSE = (1/n) Σ (Prediction − Actual)²

Squares:

4, 16, 36

Average:

(4 + 16 + 36) / 3 = 18.6667

Interpretation:

The model is currently making a lot of mistakes.

---

# ❓The Big Question

The computer now asks:

> "Should I increase the weight or decrease it?"

It doesn't know.

So it performs an experiment.

---

# 🔬 Tiny Experiment

Increase the weight by a tiny amount.

This tiny test is called **h**.

Important:

- h is **NOT** the learning rate.
- h is only used to observe how the loss reacts.

Exactly like a doctor trying a slightly larger dosage.

---

# 🧠 One Sentence Rule

The derivative answers:

> "If I change the weight a tiny amount, how quickly does the loss change?"

---

# 🚗 Learning Rate Analogy

Derivative = GPS

Learning Rate = Accelerator Pedal

The GPS tells you **which direction**.

The accelerator decides **how far you move**.

---

# 📋 CPU Perspective

```
Current Weight
      │
      ▼
Predict
      │
      ▼
Calculate Error
      │
      ▼
Calculate Loss
      │
      ▼
Calculate Gradient
      │
      ▼
Update Weight
      │
      ▼
Repeat
```

---

# ⚠️ Common Misconceptions

❌ h is the learning rate.

✅ h is only used to measure the model's reaction.

---

❌ The derivative tells us how far to move.

✅ The derivative only tells us the direction and sensitivity.

---

# 🧠 Engineer's Summary

The algorithm repeats the same loop forever:

1. Predict
2. Measure error
3. Calculate loss
4. Measure sensitivity (gradient)
5. Update weights
6. Repeat

---

# 📝 Exercises

1. Why can't the computer choose the correct weight immediately?
2. Why do we square the errors?
3. What does the weight represent?
4. Explain the doctor analogy in your own words.

---

# 📚 Coming Next

Chapter 2 — Building Gradient Descent From Scratch

We'll derive every formula ourselves without memorizing anything.
