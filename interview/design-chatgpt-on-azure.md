# Design ChatGPT on Azure in 60 seconds

**Question.** Design a ChatGPT-style app on Azure. You have 60 seconds.

![ChatGPT-style design on Azure](../images/design-chatgpt-on-azure.jpg)

This is a design exercise, not OpenAI's real architecture.

1. **Front Door** for global entry and a web application firewall.
2. **API Management** checks who the user is and caps how many tokens each one can use.
3. The **chat API on Container Apps**, streaming the answer back as it's generated.
4. **Azure OpenAI in two regions.** When one returns 429 (too many requests), the call goes to the other.
5. **Cosmos DB** for chat history.
6. **Azure AI Search** to find the user's documents when the answer needs them.
7. **Content Safety** on every prompt and answer.

**The one-line summary:** global entry, a gateway with limits, and models in more than one region.

Video version: https://www.youtube.com/shorts/4L8dw8_Ofvo
