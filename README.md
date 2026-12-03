# Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques
Objective: The goal of this experiment is to design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Create prompts using various AI prompting techniques to guide your experiment, data collection, analysis, and report creation.
## Aim: 
To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics):
* Zero-shot Prompting
* Few-shot Prompting
* Chain of Thought
* Persona Pattern
* Reverse Prompting
* Graph Prompting
* Active Prompting

## Algorithm: 
## Prompt:
## Output:

### 1. Define the Scenario and Use Case:
* **Scenario:** An online retail store wants to improve customer experience, reduce cart abandonment, and automate customer support using Generative AI. The system will assist shoppers in finding products, resolving order queries, and handling returns efficiently.
* **Target Audience:** Online shoppers, e-commerce store managers, and customer support teams.
* **Main Objectives:**
  * Increase conversion rates by providing personalized product recommendations.
  * Reduce customer support response time by 50%.
  * Automate order tracking, refund eligibility checks, and FAQ handling.
  * Minimize cart abandonment through proactive assistance.

---

### 2. Prompt Generation for Different Prompt Patterns:

#### A. Zero-shot Prompting
* **Prompt:**
  > "Suggest 3 budget-friendly wireless earbuds under ₹3,000 for daily gym workouts and list one key feature for each."
* **Sample Output (AI Tool 1 - ChatGPT / AI Tool 2 - Gemini):**
  > * 1. OnePlus Nord Buds 3 Pro
	> * • Key Feature: IP55 dust and sweat resistance paired with up to 49dB Active Noise Cancellation to block out loud gym music.
  > * 2. Realme Buds Air 6
	> * • Key Feature: IP55 water resistance with 12.4mm Deep Bass Drivers and fast charging (10 minutes of charge gives 7 hours of playback).
  > * 3. Realme Buds T310
	> * • Key Feature: IP55 sweat protection combined with 46dB Hybrid ANC and up to 40 hours of total battery life.

#### B. Few-shot Prompting
* **Prompt:**
  > "Classify the e-commerce customer review sentiment and tag the issue category based on the examples below:
  > 
  > Review: 'The dress fits perfectly and arrived a day early!'
  > Sentiment: Positive | Category: Delivery & Sizing
  > 
  > Review: 'The zipper broke on the first day of use.'
  > Sentiment: Negative | Category: Product Quality
  > 
  > Review: 'The shoes are comfortable, though the box was slightly damaged.'
  > Sentiment: Neutral | Category: Packaging"
* **Sample Output:**
  > *  Negative | Category: Product Quality & Customer Support
#### C. Chain of Thought (CoT) Prompting
* **Prompt:**
  > "A customer bought a jacket for ₹4,000 using a 20% discount coupon. Later, they returned it, and the store deducts a ₹150 return shipping fee on discounted items. Calculate the exact refund amount step by step."
* **Sample Output:**
  > * **Step 1:** Original price of the jacket = ₹4,000.
  > * **Step 2:** Calculate 20% discount = 20% of ₹4,000 = ₹800.
  > * **Step 3:** Amount paid by customer = ₹4,000 - ₹800 = ₹3,200.
  > * **Step 4:** Deduct return shipping fee = ₹3,200 - ₹150 = ₹3,050.
  > * **Final Refund Amount:** ₹3,050.
#### D. Persona Pattern
* **Prompt:**
  > "Act as a senior E-Commerce Conversion Rate Optimization (CRO) specialist. A fashion website has a 72% cart abandonment rate on mobile devices. Give 3 actionable fixes to reduce this drop-off."
* **Sample Output:**
  > *  • Eliminate Surprise Costs Before Checkout: Display shipping fees, taxes, and any free-shipping thresholds directly inside the slide-out cart drawer so shoppers aren't hit with unexpected charges on the final screen.
  > *  • Enable One-Tap Express Checkout & Guest Mode: Remove mandatory account creation and add prominent, thumb-friendly buttons for Apple Pay, Google Pay, and UPI at the very top of the checkout flow to cut typing friction on small screens.
  > *  • Add Size Confidence & Easy Return Reassurance: Place a quick "True to Size" fit indicator and a clear "Free 30-Day Returns" badge directly below the checkout button to calm last-second sizing anxiety common in mobile fashion shopping.
#### E. Reverse Prompting
* **Prompt:**
  > "I want to generate high-converting product descriptions for eco-friendly skincare products on my e-commerce store. Ask me 5 essential questions first so you can write the best possible description."
* **Sample Output:**
  > * 1. What is the specific product and its hero ingredients? (e.g., a hydrating hyaluronic acid serum or a bamboo charcoal cleanser)
  > * 2. Who is your target customer, and what main skin concern does this solve? (e.g., busy professionals with sensitive, dry skin)
  > * 3. What makes it genuinely eco-friendly? (e.g., refillable glass packaging, zero-waste bars, organic certifications, or vegan/cruelty-free formulas)
  > * 4. What is your brand’s voice and tone? (e.g., clinical and trustworthy, warm and earthy, or playful and minimalist)
  > * 5. Where will this description appear, and what is your ideal word count? (e.g., a 150-word Shopify product page with bullet points vs. a quick Amazon listing)
#### F. Graph Prompting
* **Prompt:**
  > "Represent the relationships between the following e-commerce entities as a structured knowledge graph (Node -> Relationship -> Node) to build a recommendation engine:
  > Entities: Customer (Riya), Product (Running Shoes), Category (Footwear), Brand (Nike), Accessory (Ankle Socks), Review (5-Star)."
* **Sample Output:**
  > * `(Customer: Riya)` --[PURCHASED]--> `(Product: Running Shoes)`
  > * `(Product: Running Shoes)` --[BELONGS_TO]--> `(Category: Footwear)`
  > * `(Product: Running Shoes)` --[MANUFACTURED_BY]--> `(Brand: Nike)`
  > * `(Product: Running Shoes)` --[FREQUENTLY_BOUGHT_WITH]--> `(Accessory: Ankle Socks)`
  > * `(Customer: Riya)` --[WROTE]--> `(Review: 5-Star)` --[FOR]--> `(Product: Running Shoes)`
  
#### G. Active Prompting
* **Prompt:**
  > "Here are 3 ambiguous customer support queries from an e-commerce store:
  > 1. 'It doesn't work.'
  > 2. 'Where is my stuff?'
  > 3. 'I want my money back.'
  > Identify which query has the highest uncertainty for an automated bot, explain why, and provide the ideal clarifying response."
* **Sample Output:**
  > * *Query 1 ("It doesn't work.") has the highest uncertainty for an automated customer support bot.
  > * Why It Has the Highest Uncertainty
  > * • Missing Subject ("It"): Unlike Query 2 (clearly about order tracking) or Query 3 (clearly about a refund/return), "It" could refer to a physical product defect, a discount coupon code at checkout, a payment gateway error, a broken tracking link, or an account login issue.
  > * • Multiple Intent Paths: Because the bot cannot tell whether the problem is pre-purchase (website/promo bug) or post-purchase (broken item), routing it automatically risks giving irrelevant troubleshooting steps and frustrating the customer.
---

## Conclusion:
In this experiment, seven distinct prompt engineering patterns—Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph, and Active Prompting—were successfully designed and applied to an E-Commerce Customer Support and Product Recommendation System. Through this implementation, it was observed that structured techniques such as Few-shot and Chain of Thought significantly improve response accuracy, logical step-by-step reasoning, and output formatting compared to basic Zero-shot prompts. Furthermore, advanced patterns like Persona, Reverse, Graph, and Active Prompting effectively handle specialized e-commerce requirements, including conversion optimization, interactive requirement gathering, product relationship mapping, and resolving ambiguous customer queries. Overall, the experiment demonstrates that choosing the appropriate prompt pattern directly enhances the reliability and usefulness of Generative AI in automated e-commerce workflows.


## Result:
The various types of prompts for the E-Commerce use case were designed and compared across different AI tools successfully.
