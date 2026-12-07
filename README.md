# Ex.No.4 – Scenario-Based Report Development Utilizing Diverse Prompting Techniques

## Objective

The goal of this experiment is to design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Various AI prompting techniques are used to guide the chatbot in answering customer queries effectively.

## Aim

To design an AI-powered retail customer support chatbot using different prompting techniques to handle customer inquiries related to products, orders, payments, returns, and refunds, and to evaluate its responses.

## Algorithm

1. Start the chatbot application.
2. Define the chatbot's role as a retail customer support assistant.
3. Collect customer queries as input.
4. Identify the type of customer query.
5. Apply suitable prompting techniques to generate responses.
6. Process the customer query using an AI model.
7. Generate relevant and understandable responses.
8. Display the chatbot response to the customer.
9. Evaluate the responses based on accuracy, relevance, clarity, and customer satisfaction.
10. Stop the chatbot application.

## Prompt

### 1. Role-Based Prompting

**Definition:**

Role-based prompting assigns a specific role or identity to the AI model to generate responses according to that role.

**Prompt:**

"Act as a professional customer support assistant for an online retail store. Help customers with product inquiries, order tracking, payment issues, and return requests. Respond politely and provide simple solutions."

**Generated Output:**

Customer: Hi, I want to know the status of my order.

Chatbot: Hello! I'd be happy to help you track your order. Please provide your order ID so that I can assist you.

### 2. Few-Shot Prompting

**Definition:**

Few-shot prompting provides a few examples to the AI model so that it understands the expected response format and generates similar answers.

**Prompt:**

"Answer customer queries in a polite and helpful manner using the following examples.

Example 1:
Customer: What are your store timings?
Chatbot: Our store is open from 9 AM to 9 PM every day.

Example 2:
Customer: Can I return a damaged product?
Chatbot: Yes, damaged products can be returned according to our return policy. Please provide your order details.

Now answer:

Customer: Do you provide free delivery?"

**Generated Output:**

Chatbot: Yes! We provide free delivery on eligible orders. Delivery charges may apply depending on the order value and delivery location.

### 3. Chain-of-Thought / Step-by-Step Prompting

**Definition:**

Step-by-step prompting instructs the AI model to approach a problem systematically and provide an organized response. The chatbot can use this approach to identify customer issues and present clear solutions without exposing internal reasoning.

**Prompt:**

"A customer reports that their online payment was successful, but the order confirmation was not received. Identify the issue and provide a step-by-step solution in simple English."

**Generated Output:**

Chatbot:

We understand your concern. Please follow these steps:

1. Check whether the payment was successfully deducted from your bank account.
2. Check your registered email and SMS for an order confirmation.
3. Visit the order history section in your account.
4. If the order is not displayed, contact customer support with your payment transaction ID.
5. Avoid making another payment until the issue is verified.

We apologize for the inconvenience and appreciate your patience.

### 4. Contextual Prompting

**Definition:**

Contextual prompting provides background information about a situation before asking the AI model to generate a response. This helps the chatbot understand the customer's problem and provide relevant assistance.

**Prompt:**

"A customer purchased a wireless headphone from an online retail store five days ago. The product is not working properly, and the customer wants a replacement. The store allows replacement requests within seven days of delivery for eligible products. Generate a polite response explaining the replacement procedure."

**Generated Output:**

Chatbot:

We are sorry that your wireless headphones are not working properly.

Since your purchase was made five days ago, you may be eligible for a replacement under our seven-day replacement policy.

Please follow these steps:

1. Open your order history.
2. Select the wireless headphone order.
3. Choose the return or replacement option.
4. Select the reason as "Product not working."
5. Submit your replacement request.

Our support team will review your request and assist you further.

## Output

The AI-powered retail customer support chatbot successfully generates responses for different customer inquiries.

**Sample Chatbot Interaction:**

Customer: Hello!

Chatbot: Hello! Welcome to our online retail store. How can I help you today?

Customer: I want to know about your return policy.

Chatbot: We accept eligible return requests according to our return policy. Please provide your order details so I can guide you.

Customer: My product arrived damaged.

Chatbot: We are sorry for the inconvenience. Please share your order ID and a photograph of the damaged product. Our support team can help you with the replacement or refund process based on the applicable policy.

Customer: Thank you!

Chatbot: You're welcome! Thank you for shopping with us. Have a great day!

## Result

Thus, an AI-powered retail customer support chatbot was successfully designed using different prompting techniques. The chatbot generated relevant, polite, and helpful responses for customer inquiries related to products, orders, payments, and returns. The experiment demonstrated how effective prompt engineering can improve chatbot performance and customer experience in a retail environment.
