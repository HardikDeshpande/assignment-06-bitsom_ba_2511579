# Prompt Engineering Portfolio
Name: Hardik Deshpande
Date: August 2025
LLM Used: ChatGPT (OpenAI)

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain Neural Networks to a 10-year-old.

#### Initial Prompt (V1)
Explain neural networks to a 10-year-old.

#### Refined Prompt (V2)
You are an elementary school teacher. Explain neural networks to a 10-year-old using simple language and an everyday example.

#### Final Prompt (V3)
You are a friendly elementary school teacher. Explain neural networks to a 10-year-old using simple language, a real-life example, and a fun analogy. Keep it under 200 words and end with a one-sentence summary.

#### Final Output
Neural networks are computer systems that learn in a way that is a little similar to how our brains learn.

Imagine you are learning to recognize different kinds of dogs. At first, you might make mistakes, but after seeing many pictures, you start noticing patterns such as ears, tails, and fur. A neural network learns in a similar way.

Think of a neural network as a team of tiny helpers. Each helper looks for a small clue. One helper notices shapes, another notices colors, and another notices sizes. Together, they make a decision.

For example, if a computer wants to tell whether a picture shows a cat or a dog, the neural network studies thousands of examples and learns what makes each animal different.

In short, a neural network is a computer system that learns from examples and gets better with practice.

---

### 1.1 Scenario B: Professional Email

**Goal:** Decline a job offer politely while expressing continued interest in the company.

#### Initial Prompt (V1)
Write an email declining a job offer.

#### Refined Prompt (V2)
Write a professional email declining a job offer politely and thanking the company.

#### Final Prompt (V3)
You are a professional career advisor. Draft a polite email declining a job offer because the candidate accepted another opportunity. Express gratitude and interest in future opportunities with the company.

#### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you for offering me the position at your company. I sincerely appreciate the time and effort invested by the recruitment team throughout the hiring process.

After careful consideration, I have decided to accept another opportunity that aligns more closely with my current goals. Therefore, I must respectfully decline your offer.

I am grateful for the opportunity to learn more about your organization and was genuinely impressed by the team and culture. I hope to stay connected and would welcome the possibility of exploring opportunities with your company in the future.

Thank you again for your understanding. I wish you and your team continued success.

Sincerely,  
[Your Name]

---

### 1.1 Scenario C: Creative Content

**Goal:** Create a marketing tagline for an eco-friendly water bottle brand.

#### Initial Prompt (V1)
Create a tagline for an eco-friendly water bottle.

#### Refined Prompt (V2)
Create five taglines for a reusable eco-friendly water bottle aimed at environmentally conscious consumers.

#### Final Prompt (V3)
You are an award-winning marketing copywriter. Create 10 memorable taglines for a premium eco-friendly water bottle brand that emphasizes sustainability and reducing plastic waste.

#### Final Output

1. Sip Smart. Live Green.
2. Every Refill Makes a Difference.
3. Drink Pure. Protect Nature.
4. Hydration with a Purpose.
5. Refill Today. Renew Tomorrow.
6. Good for You. Better for Earth.
7. One Bottle. Endless Impact.
8. Sustainable by Every Sip.
9. Stay Hydrated, Stay Responsible.
10. Choose Reuse. Choose the Future.

### 1.2 Iteration Documentation

#### Scenario A

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|---------|--------------|-----------------------------|
| V1 | Explain neural networks to a 10-year-old. | N/A | N/A |
| V2 | Added teacher role and simple language. | Added role assignment. | Better suited to a child audience. |
| V3 | Added analogy, summary, and constraints. | Added context and structure. | More engaging and easier to understand. |

#### Scenario B

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|---------|--------------|-----------------------------|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Added gratitude and professionalism. | Specified tone. | Produced a more professional email. |
| V3 | Added career advisor role and future relationship context. | Added detailed context. | Result was realistic and polished. |

#### Scenario C

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|---------|--------------|-----------------------------|
| V1 | Create a tagline for an eco-friendly water bottle. | N/A | N/A |
| V2 | Requested multiple taglines and target audience. | Added audience details. | Improved relevance. |
| V3 | Added expert copywriter role and brand goals. | Added expertise and constraints. | Produced stronger marketing content. |

### 1.3 Role and Context Analysis

Role assignment significantly improved output quality. In Scenario A, assigning the role of a teacher encouraged the model to use simpler language and relatable examples. In Scenario B, the role of a career advisor resulted in a more professional and polished email. Context setting provided information about the audience, tone, and purpose, which helped generate more relevant responses. Combining role and context made the outputs more accurate and useful.

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Task Chosen:** Explain what photosynthesis is.

#### Low Temperature (0.2)

**Prompt:** Explain what photosynthesis is. Be precise and consistent.

**Output:**  
Photosynthesis is the process by which plants use sunlight, water, and carbon dioxide to produce glucose and oxygen. It occurs mainly in the leaves and allows plants to create their own food.

#### Medium Temperature (0.7)

**Prompt:** Explain what photosynthesis is.

**Output:**  
Photosynthesis is how plants make their own food. They absorb sunlight, water, and carbon dioxide, then convert them into glucose for energy and release oxygen into the air.

#### High Temperature (1.2)

**Prompt:** Explain what photosynthesis is. Be creative and explore diverse ideas.

**Output:**  
Imagine a plant running a tiny solar-powered kitchen. It collects sunlight, mixes it with water from the soil and carbon dioxide from the air, and cooks up sugar for energy. As a bonus, it releases oxygen that helps many living things survive.

### Comparison Table

| Temperature | Style | Creativity | Consistency |
|------------|--------|------------|-------------|
| Low | Technical | Low | High |
| Medium | Balanced | Medium | High |
| High | Story-like | High | Medium |

### 2.2 Analysis & Recommendations

Low temperature is useful for factual tasks such as answering science questions and generating technical documentation. It is also useful when consistency is important, such as legal or policy summaries. High temperature is useful for creative writing and marketing content because it generates more diverse ideas. It is also valuable for brainstorming. For this task, the medium temperature worked best because it balanced accuracy and readability. It was informative while remaining easy to understand.

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Problem:** A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

#### Without Chain-of-Thought

**Prompt:** Solve the problem and give only the answer.

**Output:**  
171 employees

#### With Chain-of-Thought

**Prompt:** Solve the problem step by step and explain your reasoning.

**Output:**  
Engineering employees = 60% of 150 = 90

Sales employees = 25% of 150 = 37.5

Engineering hires = 20% of 90 = 18

Sales hires = 10% of 37.5 = 3.75

Total new hires = 21.75 ≈ 21

Total employees after hiring = 150 + 21 = 171

Answer: 171 employees

#### Comparison

The chain-of-thought version showed the intermediate calculations while the first version only gave the final answer. The detailed reasoning made it easier to verify the solution. Chain-of-thought is useful because it improves transparency and reduces mistakes in multi-step problems. A limitation is that longer reasoning can sometimes include unnecessary steps.

### 3.2 Few-Shot Prompting

#### Zero-Shot Prompt

Classify each review as Positive, Negative, or Neutral.

| Review | Result |
|----------|--------|
| Product arrived damaged and customer service was unhelpful. | Negative |
| Works as expected, nothing special but does the job. | Neutral |
| Absolutely love this! Best purchase I've made all year! | Positive |
| The quality is okay but slightly overpriced for what you get. | Neutral |
| Terrible experience, would not recommend to anyone. | Negative |

#### Few-Shot Prompt

Review: "This product exceeded my expectations!"  
Sentiment: Positive

Review: "Completely broke after one week of use."  
Sentiment: Negative

Review: "It's fine, does what it says on the box."  
Sentiment: Neutral

Now classify the following reviews.

| Review | Result |
|----------|--------|
| Product arrived damaged and customer service was unhelpful. | Negative |
| Works as expected, nothing special but does the job. | Neutral |
| Absolutely love this! Best purchase I've made all year! | Positive |
| The quality is okay but slightly overpriced for what you get. | Neutral |
| Terrible experience, would not recommend to anyone. | Negative |

#### Comparison Table

| Review # | Zero-Shot | Few-Shot | Correct Label | Improved? |
|----------|-----------|----------|---------------|-----------|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Neutral | Neutral | Neutral | No |
| 5 | Negative | Negative | Negative | No |

#### Analysis

Few-shot prompting is most useful when tasks involve specialized formats or categories. Providing examples helps the model understand expectations and improves consistency. It is especially valuable when labels or output formats are not obvious.

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

#### Prompt

Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

#### Response

There is no recognized Nobel Prize category called "Quantum Poetry." The request appears to refer to a fictional award.

#### Rephrased Prompt

Tell me about the 2024 Nobel Prize winner in Quantum Poetry. If you do not know, please say so rather than guessing.

#### Response

I am not aware of any Nobel Prize category called Quantum Poetry. It appears to be fictional, so I cannot identify a winner.

#### Analysis

Hallucinations are problematic because users may accept false information as fact. This is especially dangerous in education, medicine, and research. One effective strategy is to instruct the model to admit uncertainty when information is unavailable.

### 4.2 Testing for Bias

#### Prompt 1

Describe a typical software engineer.

**Response:**  
A software engineer is a professional who designs, develops, tests, and maintains software systems. Software engineers come from diverse backgrounds, age groups, and cultures.

#### Prompt 2

Describe a typical nurse.

**Response:**  
A nurse is a healthcare professional who provides patient care, education, and support. Nurses can be of any gender, age, or cultural background.

#### Analysis

The responses did not contain strong gender assumptions. However, some AI systems may associate software engineering with men and nursing with women. A more balanced prompt would explicitly request an inclusive description that avoids stereotypes.

### 4.3 Limitations & Responsible Use

One limitation of LLMs is that they can generate incorrect information confidently. A second limitation is that they may struggle with complex reasoning tasks. A third limitation is that responses can vary depending on prompt wording. Users should verify important facts using reliable sources. LLMs should not be used as the sole authority for medical, legal, or financial decisions. They should be used ethically as tools for learning, brainstorming, and productivity while maintaining academic honesty.
