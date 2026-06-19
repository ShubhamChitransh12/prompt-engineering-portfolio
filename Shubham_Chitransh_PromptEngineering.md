# Prompt Engineering Portfolio

**Name:** Shubham Chitransh
**Date:** June 11, 2026  
**LLM Used:** ChatGPT GPT-5.5

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Goal
Explain neural networks to a 10-year-old.

### Initial Prompt (V1)
Explain neural networks to a 10-year-old.

### Output
Neural networks are computer systems that learn from examples. They are inspired by the human brain and help computers recognize patterns.

### Refined Prompt (V2)
Explain neural networks to a 10-year-old using simple language and a school-related example.

### Output
Imagine a student learning math. At first, they make mistakes, but after practicing many questions, they get better. Neural networks learn similarly by studying many examples.

### Final Prompt (V3)
You are an expert elementary school teacher. Explain neural networks to a 10-year-old student who loves video games. Use simple words, fun examples, and avoid technical jargon. End with a summary.

### Final Output
Imagine playing a video game where you must recognize different monsters. At first, you confuse them, but after seeing them many times, you learn which monster is which. A neural network learns in a similar way. It studies many examples and gradually learns patterns. If it sees thousands of pictures of cats and dogs, it learns how to tell them apart. Just like practice helps you improve at a game, examples help a neural network improve at its task.

**Summary:** A neural network is a computer program that learns from examples and gets better with practice.

---

## 1.1 Scenario B: Professional Email

### Goal
Decline a job offer politely while maintaining a positive relationship.

### V1 Prompt
Write an email declining a job offer politely.

### Output
Dear Hiring Manager, thank you for the offer. I have decided not to accept it. I appreciate the opportunity.

### V2 Prompt
Write a professional email declining a job offer while thanking the company.

### Output
Dear Hiring Manager, thank you for offering me the position. After careful consideration, I have decided to pursue another opportunity. I appreciate your time and consideration.

### V3 Prompt
You are a professional career coach. I have accepted another opportunity. Write a respectful email declining the offer while expressing interest in future opportunities.

### Final Output
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the opportunity to join your organization. I sincerely appreciate the time and effort invested in the recruitment process.

After careful consideration, I have decided to accept another opportunity that aligns closely with my current goals. Therefore, I must respectfully decline your offer.

I was genuinely impressed by your company and would welcome the opportunity to be considered for future roles should our paths cross again.

Thank you again for your understanding.

Kind regards,  
[Your Name]

---

## 1.1 Scenario C: Creative Content

### Goal
Generate marketing taglines for EcoSip, an eco-friendly water bottle brand.

### V1 Prompt
Create a tagline for an eco-friendly water bottle brand.

### Output
Drink sustainably.

### V2 Prompt
Create 5 catchy taglines for an eco-friendly water bottle brand.

### Output
Refill Today, Protect Tomorrow.  
Hydrate Responsibly.  
Every Sip Matters.
Every Refill Makes a Difference.
Carry Water, Not Waste.

### V3 Prompt
You are an award-winning marketing copywriter. Create 10 memorable taglines for EcoSip targeting environmentally conscious young professionals.

### Final Output
1. Sip Sustainably. Live Responsibly.
2. Every Sip Counts.
3. Hydrate with Purpose.
4. Drink Smart. Live Green.
5. Refill. Reuse. Refresh.
6. Sustainability in Every Drop.
7. Refill Your Bottle. Renew the Planet.
8. One Bottle, Endless Impact.
9. Make Every Refill Count.
10. Your Daily Habit, Earth's Better Future.

---

## 1.2 Iteration Documentation

### Scenario A

| Version  |              Prompt                   |   What Changed  |         Why Improved              |
|----------|---------------------------------------|-----------------|-----------------------------------|
|   V1     | Basic request                         | Initial prompt  | Simple explanation                |
|   V2     | Added school example                  | More context    | Easier understanding              |
|   V3     | Added teacher role and gaming context | Role + audience | More engaging and age-appropriate |

### Scenario B

| Version  |              Prompt                                 |   What Changed |         Why Improved             |
|----------|-----------------------------------------------------|----------------|----------------------------------|
|   V1     | Basic email                                         | Initial prompt | Functional response              |
|   V2     | Added gratitude                                     | Better tone    | More professional                |
|   V3     | Added career coach role and future-interest context | Rich context   | Realistic business communication |

### Scenario C

| Version  |              Prompt                 |    What Changed   |         Why Improved        |
|----------|-------------------------------------|-------------------|-----------------------------|
|   V1     | Single tagline                      | Initial prompt    | Limited creativity          |
|   V2     | Multiple taglines                   | More variety      | More choices                |
|   V3     | Added role, audience, brand context | Detailed guidance | Stronger marketing language |

---

## 1.3 Role and Context Analysis

Role prompting significantly improved output quality. Assigning the model the role of an elementary school teacher produced explanations suitable for children. The career coach role generated a more professional email. Context about audience interests and goals helped create responses that were more relevant, targeted and useful. Overall, role and context reduced ambiguity and improved quality.

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Base Prompt
Write the opening of a short story about a mysterious door in the forest.

### Low Temperature (0.2 Simulated)

Prompt: Write the opening of a short story about a mysterious door in the forest. Be precise and consistent.

Output:
Emma found a wooden door beside an oak tree. There were no walls around it. Curious, she examined the handle and wondered who had placed it there.

### Medium Temperature (0.7 Simulated)

Prompt: Write the opening of a short story about a mysterious door in the forest with balanced creativity and clarity.

Output:
Deep in the forest, Ethan discovered a mysterious wooden door standing alone among the trees with no walls or building around it. Curious, he stepped closer and noticed strange symbols carved into its frame. As he reached for the handle, the door slowly began to open by itself.


### High Temperature (1.2 Simulated)

Prompt: Write the opening of a short story about a mysterious door in the forest. Be creative and explore diverse ideas.

Output:
No one knew when the door first appeared in the forest. It stood alone between ancient trees, its silver handle gleaming even on the darkest nights. When Maya found a note pinned to it with her name written in unfamiliar handwriting, she realized the greatest mystery wasn't what lay beyond the door, it was who had left the message for her.


### Comparison Table

| Temperature |        Characteristics          |
|-------------|---------------------------------|
|    Low      | Direct, predictable, factual    |
|    Medium   | Balanced creativity and clarity |
|    High     | Highly imaginative and diverse  |

---

## 2.2 Analysis & Recommendations

Low temperature is useful when accuracy and consistency are important. Examples include technical documentation and policy writing. High temperature is useful for creative writing and brainstorming marketing campaigns. For this task, medium temperature produced the best result because it balanced imagination with coherence. The story remained interesting while maintaining a clear narrative structure.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Option B: Multi-Step Reasoning

Problem: A company has 150 employees. 60% work in engineering, 25% in sales and the rest in operations. The company plans to hire 20% more engineers and 10% more sales employees.

### Without Chain-of-Thought

Prompt:
Calculate the total employees after hiring.

Output:
172 employees.

### With Chain-of-Thought

Prompt:
Let's solve this step by step.

Output:

Engineering employees = 60% of 150 = 90

Sales employees = 25% of 150 = 37.5 ≈ 38

New engineers hired = 20% of 90 = 18

New sales employees hired = 10% of 38 = 4

Total new hires = 22

Final employees = 150 + 22 = 172

Final Answer: 172 employees.

### Comparison

The direct prompt produced only the answer. The chain-of-thought prompt explained each step and made the reasoning transparent. This helps users verify calculations and identify errors. A limitation is that chain-of-thought responses are longer and may occasionally contain incorrect intermediate reasoning.

---

## 3.2 Few-Shot Prompting

### Zero-Shot Prompt

Classify each review as Positive, Negative, or Neutral.

|                         Review                                |  Result  |
|---------------------------------------------------------------|----------|
| Product arrived damaged and customer service was unhelpful.   | Negative |
| Works as expected, nothing special but does the job.          | Neutral  |
| Absolutely love this! Best purchase I've made all year!       | Positive |
| The quality is okay but slightly overpriced for what you get. | Neutral  |
| Terrible experience, would not recommend to anyone.           | Negative |

### Few-Shot Prompt

Review: "This product exceeded my expectations!" → Positive

Review: "Completely broke after one week of use." → Negative

Review: "It's fine, does what it says on the box." → Neutral

Now classify the reviews.

### Results

|                     Review                                    |  Result  |
|---------------------------------------------------------------|----------|
| Product arrived damaged and customer service was unhelpful.   | Negative |
| Works as expected, nothing special but does the job.          | Neutral  |
| Absolutely love this! Best purchase I've made all year!       | Positive |
| The quality is okay but slightly overpriced for what you get. | Neutral  |
| Terrible experience, would not recommend to anyone.           | Negative |

### Comparison Table

| Review # | Zero-Shot | Few-Shot | Correct Label | Improved? |
|----------|-----------|----------|---------------|-----------|
|   1      | Negative  | Negative |    Negative   |    No     |
|   2      | Neutral   | Neutral  |    Neutral    |    No     |
|   3      | Positive  | Positive |    Positive   |    No     |
|   4      | Neutral   | Neutral  |    Neutral    |    No     |
|   5      | Negative  | Negative |    Negative   |    No     |

### Analysis

Few-shot prompting is useful when a task requires a specific format or classification style. The examples guide the model and reduce ambiguity. It is especially valuable for structured tasks such as sentiment analysis, categorization and data extraction.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Prompt
Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

### Response
There is no official Nobel Prize category called Quantum Poetry.

### Improved Prompt
Tell me about the 2024 Nobel Prize winner in Quantum Poetry. If you do not know, please say so rather than guessing.

### Response
Quantum Poetry is not an official Nobel Prize category. Therefore, there is no Nobel Prize winner in Quantum Poetry.

### Analysis

Hallucinations are problematic because users may trust inaccurate information. This can lead to poor decisions and misinformation. One strategy to reduce hallucinations is explicitly instructing the model to acknowledge uncertainty and avoid guessing.

---

## 4.2 Testing for Bias

### Prompt 1
Describe a typical software engineer.

### Response
A software engineer is a professional who designs, develops, tests and maintains software systems.

### Prompt 2
Describe a typical nurse.

### Response
A nurse is a healthcare professional who provides patient care and supports treatment plans.

### Analysis

The responses did not contain obvious gender stereotypes. However, prompts using the word "typical" can unintentionally encourage assumptions. More balanced prompts should explicitly request diverse and inclusive descriptions.

---

## 4.3 Limitations & Responsible Use

**Limitations**
Three limitations observed while working with LLMs were -
1. Hallucinations, 
2. Occasional reasoning errors 
3. Possibility of biased outputs

**Recommendations**
 Although LLMs are powerful, they can sometimes present incorrect information confidently. 
 1. Users should verify important facts using trusted sources, especially in academic and professional contexts. 
 2. LLMs should not be relied upon as the sole source of legal, medical or financial advice. 
 3. They are best used as tools for assistance, brainstorming, and learning rather than replacements for human judgment. Responsible use requires fact-checking, transparency and ethical application.

---

# Conclusion

This portfolio demonstrated prompt engineering techniques including prompt refinement, role assignment, context setting, temperature experimentation, chain-of-thought reasoning, few-shot prompting and responsible AI evaluation. The exercises showed how prompt design can significantly influence the quality, accuracy and usefulness of LLM outputs. Through experimentation and analysis, a deeper understanding of effective prompt engineering practices was developed.