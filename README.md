# Ex.No.4 – Scenario-Based Report Development Utilizing Diverse Prompting Techniques

### NAME: VIJAYAKUMAR S

### REG NO: 212224040359
## 1. Objective

The objective of this experiment is to design and develop an AI-powered chatbot capable of handling customer inquiries in an online retail environment. The chatbot uses different prompting techniques to understand customer queries and generate accurate, relevant, polite, and helpful responses. It assists customers with product information, order tracking, payment issues, returns, and refunds.

## 2. Aim

To design an AI-powered retail customer support chatbot using various prompting techniques, such as Role-Based Prompting, Few-Shot Prompting, Step-by-Step Prompting, and Contextual Prompting, and evaluate its performance in handling customer inquiries.

## 3. Introduction

Artificial Intelligence (AI) chatbots are widely used in the retail industry to provide automated customer support. They help customers obtain information, resolve common issues, and receive assistance without waiting for a human support representative.

Prompt engineering is the process of designing effective instructions for AI models to generate desired outputs. By applying different prompting techniques, a chatbot can understand customer requirements and provide suitable responses.

In this experiment, four prompting techniques are implemented to demonstrate how prompt engineering improves the performance of a retail customer support chatbot.

## 4. Algorithm

1. Start the chatbot application.
2. Define the chatbot's role as an online retail customer support assistant.
3. Collect customer queries as input.
4. Identify the category of the customer query.
5. Select an appropriate prompting technique.
6. Construct a suitable prompt based on the selected technique.
7. Process the prompt using an AI language model.
8. Generate a relevant and understandable response.
9. Display the chatbot response to the customer.
10. Evaluate the response based on accuracy, relevance, clarity, and customer satisfaction.
11. Stop the chatbot application.

## 5. Prompting Techniques

### 5.1 Role-Based Prompting

**Definition:**

Role-based prompting assigns a specific role or identity to an AI model. It helps the model generate responses according to the responsibilities and behavior associated with that role.

**Prompt:**

```text
Act as a professional customer support assistant for an online
retail store. Help customers with product inquiries, order
tracking, payment issues, and return requests.

Respond politely and provide simple and understandable
solutions to customer problems.
```

**Generated Output:**

**Customer:** Hi, I want to know the status of my order.

**Chatbot:** Hello! I'd be happy to help you track your order. Please provide your order ID so that I can assist you.

**Explanation:**

The chatbot behaves like a professional customer support representative. It understands its assigned role and responds politely while requesting the necessary information.

### 5.2 Few-Shot Prompting

**Definition:**

Few-shot prompting provides a small number of examples to an AI model before asking it to perform a task. These examples help the model understand the expected response style and format.

**Prompt:**

```text
Answer customer queries in a polite and helpful manner using
the following examples.

Example 1:
Customer: What are your store timings?
Chatbot: Our store is open from 9 AM to 9 PM every day.

Example 2:
Customer: Can I return a damaged product?
Chatbot: Yes, damaged products can be returned according to
our return policy. Please provide your order details.

Now answer the following query:

Customer: Do you provide free delivery?
```

**Generated Output:**

**Chatbot:** Yes! We provide free delivery on eligible orders. Delivery charges may apply depending on the order value and delivery location.

**Explanation:**

The chatbot follows the response pattern demonstrated in the examples. It generates a polite and relevant answer using the same conversational style.

### 5.3 Chain-of-Thought / Step-by-Step Prompting

**Definition:**

Step-by-step prompting instructs an AI model to approach a problem systematically and present an organized solution. It helps the chatbot break down complex customer issues into simple and understandable steps without exposing its internal reasoning.

**Prompt:**

```text
A customer reports that their online payment was successful,
but the order confirmation was not received.

Identify the issue and provide a step-by-step solution
in simple English.

Ensure that the response is polite and easy to understand.
```

**Generated Output:**

**Chatbot:**

We understand your concern. Please follow these steps:

1. Check whether the payment was successfully deducted from your bank account.
2. Check your registered email and SMS for an order confirmation.
3. Visit the order history section in your account.
4. If the order is not displayed, contact customer support with your payment transaction ID.
5. Avoid making another payment until the issue is verified.

We apologize for the inconvenience and appreciate your patience.

**Explanation:**

The chatbot identifies the customer's payment-related issue and provides an organized sequence of actions. This makes the solution easier to understand and follow.

### 5.4 Contextual Prompting

**Definition:**

Contextual prompting provides background information about a particular situation before asking the AI model to generate a response. This enables the model to understand the circumstances and provide more relevant answers.

**Prompt:**

```text
A customer purchased a wireless headphone from an online
retail store five days ago.

The product is not working properly, and the customer wants
a replacement.

The store allows replacement requests within seven days
of delivery for eligible products.

Generate a polite response explaining the replacement
procedure and the steps the customer should follow.
```

**Generated Output:**

**Chatbot:**

We are sorry that your wireless headphones are not working properly.

Since your purchase was made five days ago, you may be eligible for a replacement under our seven-day replacement policy.

Please follow these steps:

1. Open your order history.
2. Select the wireless headphone order.
3. Choose the return or replacement option.
4. Select the reason as "Product not working."
5. Submit your replacement request.

Our support team will review your request and assist you further.

**Explanation:**

The chatbot uses the provided purchase details and replacement policy to generate a context-aware response. It gives relevant instructions based on the customer's situation.

## 6. Sample Chatbot Interaction

The following conversation demonstrates how the AI-powered retail customer support chatbot handles a customer's inquiries.

**Customer:** Hello!

**Chatbot:** Hello! Welcome to our online retail store. How can I help you today?

**Customer:** I want to know about your return policy.

**Chatbot:** We accept eligible return requests according to our return policy. Please provide your order details so I can guide you.

**Customer:** My product arrived damaged.

**Chatbot:** We are sorry for the inconvenience. Please share your order ID and a photograph of the damaged product. Our support team can help you with the replacement or refund process based on the applicable policy.

**Customer:** Thank you!

**Chatbot:** You're welcome! Thank you for shopping with us. Have a great day!

## 7. Test Cases

The chatbot can be evaluated using the following sample test cases.

| Test Case | Customer Query | Expected Chatbot Response |
|---|---|---|
| TC01 | Hello! | Greets the customer politely. |
| TC02 | Where is my order? | Requests the order ID for tracking. |
| TC03 | Do you provide free delivery? | Explains the applicable delivery conditions. |
| TC04 | My payment was successful, but I didn't receive confirmation. | Provides payment verification steps. |
| TC05 | My product arrived damaged. | Requests order details and explains the return or replacement procedure. |
| TC06 | Can I replace my headphones? | Explains the replacement policy and procedure. |
| TC07 | How can I get a refund? | Explains the refund request procedure. |

## 8. Evaluation of Chatbot Responses

The chatbot responses are evaluated using the following criteria:

| Evaluation Criteria | Description |
|---|---|
| Accuracy | Checks whether the response provides correct information. |
| Relevance | Determines whether the response matches the customer's query. |
| Clarity | Checks whether the response is simple and understandable. |
| Politeness | Evaluates whether the chatbot communicates respectfully. |
| Helpfulness | Determines whether the response provides useful solutions. |

**Evaluation:**

The chatbot demonstrates the following capabilities:

- Understands different types of customer inquiries.
- Generates polite and professional responses.
- Provides step-by-step solutions to customer problems.
- Uses contextual information to provide relevant assistance.
- Maintains a consistent conversational style.

The chatbot should use verified store policies and order information in an actual deployment. It should not invent order statuses, payment confirmations, refund approvals, or product availability.

## 9. Advantages

1. Provides automated customer support.
2. Reduces the workload of human customer support representatives.
3. Provides quick responses to common customer inquiries.
4. Improves customer communication and experience.
5. Supports multiple types of customer queries.
6. Demonstrates the effectiveness of different prompt engineering techniques.

## 10. Applications

- Online shopping platforms.
- E-commerce customer support systems.
- Product information assistance.
- Order tracking services.
- Payment and refund assistance.
- Return and replacement support.

## 11. Output

The AI-powered retail customer support chatbot successfully generates responses for different customer inquiries using various prompting techniques.

The chatbot demonstrates the following outputs:

- Role-Based Prompting: Generates professional customer support responses.
- Few-Shot Prompting: Follows the response format demonstrated through examples.
- Step-by-Step Prompting: Provides organized solutions to customer problems.
- Contextual Prompting: Generates responses based on the background information provided.

The sample chatbot interaction demonstrates how the system communicates with customers and assists them with common retail-related issues.

## 12. Result

Thus, an AI-powered retail customer support chatbot was successfully designed using different prompting techniques, including Role-Based Prompting, Few-Shot Prompting, Step-by-Step Prompting, and Contextual Prompting.

The experiment demonstrated that effective prompt engineering helps AI models generate accurate, relevant, clear, and polite responses to customer inquiries. Hence, the chatbot can improve customer support efficiency and enhance the overall customer experience in a retail environment.

---

**Experiment Completed Successfully.**
