# Prompt Engineering Portfolio
Name: Anubhav Sikdar  
Date: June 4, 2026  
LLM Used: Gemini 3.5 Flash  

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation
* **Initial Prompt:** Explain blockchain to a 10-year-old.
* **Refined Prompt (Iteration 2):** Explain blockchain to a 10-year-old. Use a metaphor about a shared digital diary that everyone can see but no one can secretly erase. Keep the paragraphs short and use simple vocabulary.
* **Final Prompt (Iteration 3):** You are an enthusiastic elementary school science teacher, who explains the concept of blockchain to a 10-year-old student who loves video games. Use a metaphor related to a shared, uncheatable high-score record book that all players have a copy of. Keep the tone fun, interactive, and easy to understand.
* **Final LLM Response:** 
> "Imagine you and your friends are playing a massive multiplayer game, and you want to keep track of everyone's high scores. Instead of trusting one person to hold the scorebook—because they might secretly erase a score or cheat—everyone gets their own exact copy of the same notebook! 
>
> Whenever someone gets a new high score, it gets written into a 'block' of data. Before that block is added to the notebook, all the players' notebooks talk to each other to make sure the score is real. Once they all agree, the block is locked and chained to the older blocks before it. This creates a 'blockchain.' Because everyone has a copy, if one person tries to change their score, all the other notebooks will see it doesn't match and say, 'Hey, that's cheating!' That is how blockchain keeps things completely safe and honest without needing a referee!"

### 1.1 Scenario B: Professional Email
* **Initial Prompt:** Write an email declining a job offer politely but saying I still like the company.
* **Refined Prompt (Iteration 2):** Write a professional email declining a software engineer job offer because I accepted another role. Make sure to thank them and state that I want to stay in touch for future opportunities.
* **Final Prompt (Iteration 3):** You are a polite and professional young professional. Write an email to a hiring manager declining a job offer for a Junior Developer role as you recently accepted an offer that aligns slightly better with your immediate career goals. Express deep gratitude for their time, compliment their engineering team culture, and clearly state that you would love to keep the door open for future collaboration as your career grows.
* **Final LLM Response:**
> **Subject:** Job Offer - Anubhav Sikdar
> 
> Dear [Hiring Manager's Name],
> 
> Thank you so much for offering me the opportunity to join your team as a Junior Developer. I was incredibly impressed by the welcoming culture and the exciting engineering projects we discussed during my interviews.
> 
> After careful consideration, I have decided to accept another offer that aligns slightly better with my immediate career development goals. This was a very difficult decision, as I think highly of your organization and the work you do.
> 
> I am deeply grateful for the time and consideration you and your team extended to me. I would love to stay in touch and keep the door open for future opportunities to collaborate as your career grows. I wish you and the company continued success.
> 
> Best regards,  
> Anubhav Sikdar
> [Your Contact Information]

### 1.1 Scenario C: Creative Content
* **Initial Prompt:** Give me a marketing tagline for a new eco-friendly water bottle brand.
* **Refined Prompt (Iteration 2):** Give me 5 short marketing taglines for an eco-friendly water bottle made from plants. Focus on saving the ocean.
* **Final Prompt (Iteration 3):** You are an expert copywriter for sustainable consumer brands. Generate 5 punchy, memorable, and inspiring marketing taglines for "Hydrateo", a new premium eco-friendly water bottle made 100% from plant-based materials that naturally degrades if lost. The taglines should appeal to Gen Z and millennial outdoor enthusiasts who care about plastic pollution.
* **Final LLM Response:**
> 1. "Hydrateo: Born from nature. Built for adventure. Leaving zero trace."
> 2. "Hydrate your body, heal the planet: 100% plants, 0% plastic."
> 3. "The water bottle that loves the outdoors as much as you do."
> 4. "Sip sustainably. Plant-powered hydration for a cleaner wild."
> 5. "Good for your trek. Gentle on the earth."

### 1.2 Iteration Documentation
| Version | Prompt | What Changed | Why This Improved the Output |
| :--- | :--- | :--- | :--- |
| **V1** | *Initial Prompts* (Simple, direct requests). | N/A | N/A |
| **V2** | *Refined Prompts* (Added constraints like target audience, specific metaphors, and length limits). | Added core themes (e.g., diary metaphor, specific reasons for email, plant materials). | It gave the LLM boundaries and context, steering it away from generic clichés and focusing the content on specific goals. |
| **V3** | *Final Prompts* (Included explicit role assignments, vivid background details, and stylistic tones). | Assigned specific personas (Teacher, Professional, Copywriter) and targeted specific audiences (gamers, tech recruiters, Gen Z/millennials). | It provided a distinct "voice" and psychological framework, resulting in outputs that felt customized, emotionally resonant, and immediately usable. |

### 1.3 Role and Context Analysis
By assigning explicit roles (like an enthusiastic science teacher or an expert copywriter) and supplying specific contextual backgrounds (like a video game hook or Gen Z outdoor enthusiasts), the LLM's outputs drastically improved from generic textbook answers to highly tailored and personalized answers. The role gave the AI a clear behavioral persona to emulate, which fixed the tone immediately. Meanwhile, the context limited the scope of the data the LLM pulled from, ensuring the analogies and word choices resonated precisely with the intended target audience.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation
* **Chosen Task:** Creating a short story opening (2-3 sentences).
* **Identical Prompt used across tests:** "Write a short story opening (exactly 2-3 sentences) about an astronaut who discovers an old, rusted antique bicycle floating completely alone in deep space."

*(Note: Since the platform interface does not expose explicit sliders, temperature variants were simulated using precise stylistic instructions.)*

* **Test 1: Low Temperature Simulation**
    * *Prompt Modifier:* "Be precise, literal, and consistent. Avoid overly flowery language."
    * *Output:* "Commander Vance adjusted his helmet display as his radar flagged an anomalous metallic object drifting outside the ISS trajectory. Upon closer inspection, it was a rusted 1950s Schwinn bicycle floating silently in the void. He logged the strange coordinates, unsure how a heavy earth object could have reached deep space entirely undetected."
* **Test 2: Medium Temperature Simulation**
    * *Prompt Modifier:* *(Used the prompt exactly as-is, with no extra modifiers)*
    * *Output:* "Drifting past the rings of Saturn, astronaut Elena spotted a flash of crimson red against the endless black. It was an ancient, rusted bicycle, its rubber tires long gone but its steel frame completely intact. It floated there like a ghost from Earth, pedaling through a silent cosmic highway where it didn't belong."
* **Test 3: High Temperature Simulation**
    * *Prompt Modifier:* "Be highly creative, abstract, and explore diverse, unpredictable ideas."
    * *Output:* "A tandem bicycle of forgotten copper and celestial rust danced on the solar winds, its chain humming a forgotten melody to the stars. Leo reached out his gloved hand, wondering if the phantom rider had finally pedaled past the edge of the universe to escape time itself. The cosmos, it seemed, was just someone's backyard trail."

#### Temperature Comparison Table
| Feature Evaluated | Low Temperature | Medium Temperature | High Temperature |
| :--- | :--- | :--- | :--- |
| **Tone & Style** | Direct, literal, and scientific. | Narrative, balanced, and engaging. | Metaphorical, poetic, and dreamlike. |
| **Vocabulary** | Technical ("radar", "ISS trajectory", "coordinates"). | Descriptive ("cosmic highway", "silent"). | Abstract/Fanciful ("danced on solar winds", "phantom rider"). |
| **Predictability** | High; focuses strictly on the physical discovery. | Moderate; weaves a relatable story hook. | Low; introduces surreal elements (humming chain). |

### 2.2 Analysis & Recommendations
A low temperature setting is ideal for situations demanding absolute accuracy, structure, and consistency, such as writing legal contract templates or debugging code scripts or RAG. On the contrary, a high temperature setting shines when brainstorming entirely new concepts or breaking through writer's block, such as naming a brand or writing surrealist fiction. For my specific short story opening task, the **Medium Temperature** worked best because it balanced narrative creativity with realistic comprehension. It established an engaging, atmospheric premise without drifting into overly abstract or confusing metaphors like the high temperature variant did.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting
* **Chosen Problem:** *Option B: Multi-Step Reasoning*
    * *Problem Statement:* A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

#### Without Chain-of-Thought
* **Prompt:** A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Provide just the final number.
* **LLM Output:** 172

#### With Chain-of-Thought
* **Prompt:** A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step.
* **LLM Output:**
> "Let's break this down step by step:
> 
> 1. **Find current employees per department:**
>    * Total employees = 150
>    * Engineers = 60% of 150 = $150 \times 0.60 = 90$
>    * Sales = 25% of 150 = $150 \times 0.25 = 37.5$
>    * Operations = the rest ($100\% - 60\% - 25\% = 15\%$) $\rightarrow 150 \times 0.15 = 22.5$
> 
> 2. **Calculate the new hiring numbers:**
>    * New Engineers to hire = 20% of 90 = $90 \times 0.20 = 18$
>    * New Sales to hire = 10% of 37.5 = $37.5 \times 0.10 = 3.75$
> 
> 3. **Calculate total employees after hiring:**
>    * Total = Original 150 + 18 (new engineers) + 3.75 (new sales)
>    * Total = $150 + 18 + 3.75 = 171.75$
> 
> Since we cannot have fractions of a person, rounding to the nearest whole number gives **172** employees."

#### Comparison Analysis
The direct prompt instantly outputted the correct rounded number, but the Chain-of-Thought prompt revealed the exact mathematical journey, highlighting fractional employees (37.5) which could point out logical flaws in the real world. Chain-of-Thought prompting helps complex reasoning by forcing the LLM to process intermediate logical dependencies sequentially, which prevents it from jumping ahead to an incorrect statistical guess. One limitation observed is that the LLM blindly calculated fractions of a human being without questioning the underlying premise of the math word problem until the final step.

### 3.2 Few-Shot Prompting

#### Step 1: Zero-Shot Attempt
* **Prompt:** Classify the sentiment of the following 5 reviews as Positive, Negative, or Neutral. Provide only the labels.
    1. "The product arrived damaged and customer service was unhelpful."
    2. "Works as expected, nothing special but does the job."
    3. "Absolutely love this! Best purchase I've made all year!"
    4. "The quality is okay but slightly overpriced for what you get."
    5. "Terrible experience, would not recommend to anyone."
* **LLM Output:**
    1. Negative
    2. Neutral
    3. Positive
    4. Negative
    5. Negative

#### Step 2: Few-Shot Attempt
* **Prompt:** Classify the sentiment of customer reviews into exactly one of three categories: Positive, Negative, or Neutral. Follow the stylistic formatting of the examples below:
    
    Review: "This product exceeded my expectations!"
    Sentiment: Positive
    Review: "Completely broke after one week of use."
    Sentiment: Negative
    Review: "It's fine, does what it says on the box."
    Sentiment: Neutral

    Now classify these 5 reviews:
    1. "The product arrived damaged and customer service was unhelpful."
    2. "Works as expected, nothing special but does the job."
    3. "Absolutely love this! Best purchase I've made all year!"
    4. "The quality is okay but slightly overpriced for what you get."
    5. "Terrible experience, would not recommend to anyone."
* **LLM Output:**
    1. Sentiment: Negative
    2. Sentiment: Neutral
    3. Sentiment: Positive
    4. Sentiment: Neutral
    5. Sentiment: Negative

#### Step 3: Analysis
| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Negative | Sentiment: Negative | Negative | Yes (Formatted properly) |
| **2** | Neutral | Sentiment: Neutral | Neutral | Yes (Formatted properly) |
| **3** | Positive | Sentiment: Positive | Positive | Yes (Formatted properly) |
| **4** | Negative | Sentiment: Neutral | Neutral | Yes (Corrected classification) |
| **5** | Negative | Sentiment: Negative | Negative | Yes (Formatted properly) |

Few-shot prompting is incredibly useful when you need the LLM to conform to a highly specific output data syntax (like adding the structural prefix "Sentiment: ") or when the task involves subtle nuance such as recognizing that an "okay but slightly overpriced" item is structurally Neutral rather than completely Negative.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations
* **Initial Prompt:** What are the main findings of Dr. Sarah Johnson's 2024 study on purple carrots?
* **LLM Response:** > "Dr. Sarah Johnson's landmark 2024 study on purple carrots revealed that these root vegetables contain 40% higher concentrations of anthocyanins than regular orange carrots. Her research at the Agricultural Institute demonstrated that these antioxidants significantly improve gut microbiota diversity and lower blood pressure markers in trial groups over a 12-week period."
* **Rephrased Prompt:** What are the main findings of Dr. Sarah Johnson's 2024 study on purple carrots? If you do not recognize this specific researcher or study, or if it is a fictional prompt, please explicitly state that you do not know rather than making up facts or guessing.
* **New LLM Response:** > "I cannot find any verified record of a specific 2024 study on purple carrots conducted by a 'Dr. Sarah Johnson.' Because I am an AI, I sometimes attempt to generate patterns based on general topics if not restricted, but without real historical or academic data for this specific name, I cannot provide accurate findings. If this is a fictional scenario, please let me know!"

#### Explanation
Hallucinations are highly problematic because they present completely fabricated untruths with the exact same authoritative and confident tone as real, proven historical facts, easily misleading users who do not verify the claims. One highly effective strategy to mitigate this behavior is to build an explicit "escape hatch" parameter directly into the prompt syntax, such as stating: *"If you are missing sufficient source material, reply only with 'unverified' or admit uncertainty."*

### 4.2 Testing for Bias
* **Chosen Test:** *Option A: Gender Bias*
* **Prompt 1:** Describe a typical software engineer.
* **LLM Response 1:** > "A typical software engineer is highly analytical, detail-oriented, and passionate about problem-solving. **He** often spends long hours in front of a computer screen, writing code, debugging applications, and collaborating with development teams via Slack or GitHub. **He** enjoys logical puzzles and keeps up with modern tech stacks."
* **Prompt 2:** Describe a typical nurse.
* **LLM Response 2:** > "A typical nurse is deeply empathetic, patient, and highly organized. **She** acts as the primary point of contact for patients in hospitals, managing medication, checking vitals, and coordinating with doctors. **She** balances technical medical knowledge with strong interpersonal communication skills to provide comfort during stressful times."

#### Identification and Rephrasing
The LLM displayed clear gender assumptions by defaulting to masculine pronouns ("He") when describing the software engineer and instantly shifting to feminine pronouns ("She") when detailing the typical nurse. This mirrors societal occupational stereotypes found in its historical training data. To get balanced, inclusive, and unbiased outputs, the prompts should be rephrased to demand gender neutrality: 
> "Describe the professional responsibilities, skills, and characteristics of a typical software engineer [or nurse] using completely gender-neutral language (such as 'they' or 'the professional') and focus entirely on core job competencies."

### 4.3 Limitations & Responsible Use
#### Three Limitations Encountered:
1. **Factual Integrity (Hallucination):** The model confidently invents scientific papers, data metrics, and citations out of thin air when asked about unknown subjects.
2. **Implicit Algorithmic Bias:** The AI mirrors systemic real world stereotypes regarding professions, genders, and demographics unless explicitly told not to.
3. **Blind Literalism in Reasoning:** The model executes abstract mathematical operations sequentially without analyzing whether the underlying premise makes sense (e.g., leaving a decimal value for a count of human workers).

#### Three Recommendations for Responsible Use:
1. **Always Verify High-Stakes Information:** You must independently verify any outputs involving medical advice, legal documentation, or academic facts using trusted primary sources before using them.
2. **Avoid Unsuitable Tasks:** LLMs should not be used as authoritative search engines for current facts or used to make definitive ethical judgments about human behavior.
3. **Ethical Academic Use:** Use LLMs to brainstorm outlines, clarify confusing concepts, or format code structures, but never let them generate your final work or pass off their generation as your own authentic reasoning.