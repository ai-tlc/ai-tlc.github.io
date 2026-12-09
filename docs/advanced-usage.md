---
title: "Part 4: Advanced usage"
id: advanced-usage
sidebar_label: Advanced usage
slug: /advanced-usage
---
## 4.1 Choosing the right Language Model

UvA AI Chat gives you access to a range of advanced AI models (Large Language Models). The default, GPT 6 Luna, is a fast and efficient all-rounder that works well for most tasks, but for specific needs, a different model may deliver better results. For simple tasks, you might prefer a smaller, more efficient model that uses less energy.

To choose a model for a chat, click the name of the model (for example **GPT 6 Luna**) in the text box. A window opens with all available models, their provider, a short description and their energy use: the more lightning bolts, the more energy the model uses. A brain icon marks a reasoning model, which can think step by step through complex problems. Older models are listed under **Legacy models** at the bottom of the window.

<img src="/img/uploads/screenshot-2026-12-09-model-selector.png" alt="UvA AI Chat" style={{width: '100%', marginBottom: '2rem'}} />

To set a different default model for new chats, click **Settings** <Icon name="Settings" color="black" size={20} /> in the bottom left corner and choose a model under **General** > **Default Model**.

**Auto (GPT) and Auto (Claude)**

These two options are still in beta. Instead of using one fixed model, UvA AI Chat picks a suitable model for each message: from OpenAI's latest models with Auto (GPT), or from Anthropic's latest Claude models with Auto (Claude).

**Tip!** Stick to one model per chat. If you switch models, the new model may need to read the whole conversation again, which uses extra energy (see section 4.2).

The table below is a quick reference to help you choose the most suitable AI model for your task. To find out which model works best for your needs, you'll need to experiment - especially if you're running recurring, specific tasks.

### Comparison of available AI models

The energy column follows the lightning bolts in the model window: one bolt is Low, two is Medium and three is High.

| Model | General Use Cases | Knowledge Cutoff | Energy / Cost (relative) | Type | Context Window Input | Context Window Output |
| --- | --- | --- | --- | --- | --- | --- |
| GPT 6 Luna (default) | Everyday reasoning, high-volume work, quick and efficient answers to most questions | 18-05-2026 | Medium | Efficient reasoning model | 1M | 128K |
| GPT 6.1 Sol | Complex reasoning, coding, agentic workflows, long-running and document-heavy academic and professional work | 30-04-2026 | High | Advanced reasoning model | 1M | 128K |
| GPT 6.1 Terra | Strong reasoning, reliable coding and agentic work at an efficient cost | 01-06-2026 | Medium | Balanced reasoning model | 1M | 128K |
| Claude Sonnet 5.5 | Everyday coding, agentic workflows and professional work; combines speed and capability | 06-2026 | High | Hybrid reasoning model | 1M | 128K |
| Claude Haiku 5.5 | Quick questions, summaries and everyday tasks | 06-2026 | Medium | Fast lightweight reasoning model | 1M | 128K |
| Gemini 4 Argon | Complex reasoning, coding and in-depth analysis of long documents | 03-2026 | High | Advanced reasoning model | 1M (shared with output) | 64K |
| Gemini 4 Hydrogen | Everyday tasks, quick answers and multi-step work | 03-2026 | Medium | Fast reasoning model | 1M (shared with output) | 64K |
| Auto (GPT) (beta) | Lets UvA AI Chat pick one of OpenAI's latest models for each message | Depends on the model | Depends on the model | Automatic model selection | Depends on the model | Depends on the model |
| Auto (Claude) (beta) | Lets UvA AI Chat pick one of Anthropic's latest Claude models for each message | Depends on the model | Depends on the model | Automatic model selection | Depends on the model | Depends on the model |

### Legacy models

| Model | General Use Cases | Knowledge Cutoff | Energy / Cost (relative) | Type | Context Window Input | Context Window Output |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Sonnet 5 | Coding, agentic workflows and professional work; predecessor of Claude Sonnet 5.5 | 01-2026 | High | Hybrid reasoning model | 1M | 128K |
| Claude Sonnet 4.6 | Complex analysis, coding, agentic workflows, creative work, long-context reasoning, knowledge work | 31-08-2025* | High | Hybrid reasoning model | 1M | 128K |
| Claude Haiku 4.5 | Quick tasks, summaries, document synthesis, routine operations, high-volume workflows, fast coding support | 31-07-2025 | Medium | Fast lightweight reasoning model | 200K | 64K |
| GPT 5.6 Terra | Strong reasoning and high-quality general work | 16-02-2026 | High | Balanced reasoning model | 1M | 128K |
| GPT 5.6 Luna | Everyday reasoning and high-volume work | 16-02-2026 | Medium | Efficient reasoning model | 1M | 128K |
| GPT 5.1 | Coding, complex reasoning, advanced analysis, building intelligent agents, high-quality academic or technical work | 30-09-2024 | High | Advanced reasoning model | 400K | 128K |
| GPT 5 | Complex projects, strategic analysis, advanced coding, deep reasoning, high-quality creative and academic work | 30-09-2024 | High | Advanced reasoning model | 400K | 128K |
| GPT 5 Mini | Brainstorming, concept clarification, study planning, working with text/images, faster everyday reasoning tasks | 31-05-2024 | Medium | Efficient reasoning model | 400K | 128K |
| GPT 5 Nano | Very light tasks, short summaries, quick calculations, classification, routine assistant tasks | 31-05-2024 | Low | Lightweight reasoning model | 400K | 128K |
| GPT 4.1 | Code, large documents, long-context tasks, tool use, agentic planning, structured language tasks | 01-06-2024 | Medium | Advanced non-reasoning language model | 1M | 32,768 |
| GPT 4o | Visual content interpretation, diagrams/charts, presentation feedback, general multimodal tasks | 01-10-2023 | High | Multimodal model | 128K | 16,384 |
| GPT OSS 120B | Open-source reasoning, coding, multi-step tasks, privacy-conscious or open-model workflows | 01-06-2024 | Low | Open-source reasoning model | 131K | 131K |
| Mistral Small 3.2 | Quick responses, short explanations, lightweight assistant tasks, multilingual and multimodal use | 01-12-2023 | Low | Open-source / open-weight language model | 128K | 128K |

- - -

## 4.2 Viewing your estimated energy use in UvA AI Chat

UvA AI Chat shows an estimate of the energy associated with your AI use in two places: in each chat, and in the **Usage** dashboard for all your chats together. This feature is meant to make the environmental impact of generative AI more visible and to support more mindful use of AI in study, teaching, research and work.

The numbers in this dashboard should be read as **estimates**, not as exact measurements. The actual environmental impact of an AI interaction depends on many factors, including the model used, the amount of text processed, the data centre infrastructure, hardware efficiency and the energy mix behind that infrastructure. The dashboard therefore gives an indication of energy use, rather than a precise real-time calculation.

**Why this matters**

Generative AI systems require computing power, and computing power uses energy. At the same time, it is not always easy to see how much processing happens behind a single AI interaction. A short answer may require less computation than a long conversation with uploaded files, extensive context or repeated follow-up prompts.

By showing estimated energy use and token use, UvA AI Chat helps users reflect on their own AI use. The purpose is not to discourage the use of AI, but to encourage **deliberate and efficient use**: using AI when it adds value, while avoiding unnecessary processing where possible.

This fits a broader sustainability perspective: responsible AI use is not only about whether you use AI, but also about **how** you use it.

**Energy use per chat**

Each chat shows an estimate of how much energy it has used so far. You'll find it in a badge in the top right corner of the chat, for example **~ 0.0945 Wh**. Click the badge to open the details:

* **This chat:** the estimated energy use of the chat in Wh, with a label such as *Low impact*.
* **Comparisons** that make the amount easier to picture: the water used to cool the data centre, the share of a full phone battery, and how long a 9 W LED bulb could stay on.
* **Tokens used** and **Model mix:** how many tokens the chat has used, and which models answered.
* **Reduce your usage:** a few simple tips for using less energy, such as choosing a smaller model, keeping your chats focused, being specific and sticking to one model per chat.

<img src="/img/uploads/screenshot-2026-12-09-energy-usage.png" alt="UvA AI Chat" style={{width: '100%', maxWidth: '560px', marginBottom: '2rem'}} />

**How to find your usage overview**

To view your estimated energy use:

1. Open **UvA AI Chat**.
2. Click **Settings** <Icon name="Settings" color="black" size={20} /> in the bottom-left corner.
3. In the Settings menu, click **Usage**.
4. You will see your estimated energy use, token use and model mix.

You can use the dropdown menu at the top of the Usage page to select a period, such as **Last Hour** or **Last week**.

**What the Usage dashboard shows**

The dashboard contains three main types of information: estimated energy use, used tokens and model mix.

* **Estimated energy use**\
  The dashboard shows an estimated amount of energy for the selected period, expressed in **Wh**: watt-hours. It may also translate this into a more familiar comparison, such as a percentage of a phone charge.

  This comparison is meant to make the number easier to interpret. It should not be read as an exact environmental footprint, but as a practical way to understand scale.
* **Used tokens**\
  The dashboard also shows how many **tokens** you have used. A token is a small unit of text. As a rough indication:

  > 1 token ≈ 3/4 of a word

  Token use includes the text you enter and the text generated by the AI. In some situations, it may also include additional context that the model needs to process, such as previous messages, uploaded files, project information or instructions.

  In general, more tokens means more computation. Longer conversations, large documents, repeated prompting and very detailed outputs can therefore increase estimated energy use.
* **Model mix**\
  The **Model mix** section shows which models you used during the selected period and what percentage of your usage each model represents.

  This matters because different models may require different amounts of computing power. More advanced models can be useful for complex tasks, but they are not always necessary for simple ones. Choosing a suitable model for the task can help make AI use more efficient.

**How the estimate works**

The Usage dashboard estimates energy use based on token use and assumptions about the energy cost of processing those tokens. It also uses an assumed input/output ratio and refers to published research as the basis for these calculations.

Because AI systems are complex and the exact energy use of a single interaction is difficult to determine, the dashboard should be understood as a **rough but useful indicator**. It is best used for awareness, comparison and reflection over time.

**Using AI more efficiently**

The Usage dashboard can help you make small, practical choices in how you use AI. For example:

* Write clear prompts so you need fewer repeated corrections.
* Avoid sending unnecessary long context or large files.
* Summarise long conversations before continuing, instead of carrying all previous context forward.
* Use advanced models when the task requires them, but choose lighter or more suitable options for simpler tasks where possible.
* Ask for focused outputs instead of unnecessarily long responses.
* Stick to one model per chat: if you switch models, the new model may need to read the whole conversation again.
* Upload long texts as documents instead of pasting them into the chat.

The main principle is: **use AI when it meaningfully supports your goal, and use it as efficiently as possible.** The Usage dashboard helps make that process more visible.

- - -

## 4.3 Analysing .csv files and creating graphs with UvA AI Chat

UvA AI Chat can also read and analyze your .csv documents. This allows you to gain insight into annual reports, quarterly figures, survey results, and other tabular data. In the example video, a .csv file is uploaded, after which UvA AI Chat: (1) inspects the structure of the data (columns, data types, missing values), (2) runs a few basic statistical analyses (such as summaries or comparisons over time), and (3) generates visualizations such as line charts or bar charts based on the selected columns.

You can ask UvA AI Chat to write and run code (for example in Python) to perform more advanced analyses on your data and to create customized graphs. This makes it easy to explore trends, compare periods, or highlight specific variables from your dataset.

However, if you want to use these analyses and graphs in contexts where accuracy is critical (for example in a research project, thesis, report, or any formal publication), you must carefully check that the generated code and results are correct. You cannot automatically assume that all analyses are methodologically appropriate or free of errors. Always review the code, verify the calculations, and ensure that the chosen methods match your research question and data before using the results in important work.

**Here is an example of what the graphs might look like:**

<video
  controls
  preload="metadata"
  playsInline
  style={{ width: "100%", maxWidth: "100%", height: "auto" }}

>

  <source
    src="https://ai-tlc.github.io/img/uploads/data-analysis-tool.webm"
    type="video/webm"
  />
  <source
    src="https://ai-tlc.github.io/img/uploads/data-analysis-tool.mp4"
    type="video/mp4"
  />
  Your browser does not support the video tag.
</video>

- - -

## 4.4 Writing Python code with UvA AI Chat

UvA AI chat can write and run Python code for you to analyse data, create charts, or perform calculations within a separate, safe environment. As per usual, your files stay private and separate from other users. When the AI generates graphs or images, they can appear directly in your conversation. Code is automatically shown in a separate panel where you can view, copy, or edit it. You can use the python functionality without knowing how to write python code, and you can analyse data, create charts, or perform calculations using python without knowing how to edit or write the code yourself. Is it important that the information extracted from the code is actually correct, for example, for education or research? Always check the data manually.

**Using the code**
Once you ask for python code to be generated, a separate window is generated with the code. From here, you can run the code (by clicking *Run Python*) or copy all code lines (by clicking the two pages <Icon name="Copy" color="black" size={20} /> in the top right corner). 

<img src="/img/uploads/screenshot-2026-04-07-at-17.09.50.png" alt="UvA AI Chat" style={{width: '100%', marginBottom: '2rem'}} />

- - -

## 4.5 Expanding functionality with extensions

Extensions are intended for technically savvy users who are familiar with APIs. They work as extra tools that the AI can use to handle tasks outside of the chat environment, such as retrieving information from external databases or carrying out actions in other software.

### How it works

Extensions are powerful tools that give UvA AI Chat greater capabilities by allowing the AI to make API calls to internal or external systems. They act as extra tools that enable the AI to perform tasks outside of the chat environment, such as retrieving information from a database, carrying out actions in other software (like adding an item to a to-do list), or sending and receiving data. These tools are intended for technically savvy users who are familiar with APIs, as incorrect use can trigger unintended actions in external systems.

The process involves defining the extension's details and functions, and it utilizes the API structure described in the official OpenAI documentation (via openai.com). The creation interface is shown in the provided image.

To add your own extension, click "Add extension":

* **Name:** Give your extension a name in the "Name of your Extension" field.
* **Short description:** Write a brief description of the extension.
* **Detail description:** Provide a more detailed explanation of its specialties and the steps required to execute it.
* **Headers:** Define the necessary headers for the API calls. A default "Content-Type" header with the value "application/json" is shown. You can add more headers by clicking "Add Header." The platform also supports securing header values stored in Azure Key Vault.
* **Functions:** Add the specific functions that the extension will perform by clicking "Add Function." These functions can support various API requests, including GET, POST, and PUT, allowing the extension to both retrieve data and trigger actions.
* **Submit:** Once all the details are filled out, click the "Submit" button to finalize the creation of your extension.

### Using an extension in a chat

To use one of your extensions, click the plus icon <Icon name="Plus" color="black" size={20} /> in the text box, choose **Use an extension** and select the extension. You can do this before you send your first message in a new chat, so the extension works from the start.

### Practical example of using an extension

A researcher configures an extension that communicates with the UvA library catalog API. Now they can use a prompt like:

> "Use the library extension to find the five most recent publications by author 'Adriaan van Dis'. Provide the full APA citations for each publication and a direct link to each in the catalog."
