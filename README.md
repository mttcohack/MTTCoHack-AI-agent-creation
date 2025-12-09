# MTT CoHack Challenge : Creating a custom agent in Copilot Studio 

## Introduction

In this challenge-based hackathon, we will work together on creating a custom  Agent in Copilot Studio focused on PL-7008 course.

 ![image](./images/mtt-assistant.png)

### AGENDA

- Intro & Welcome: 15 minutes
- Challenges & Cohack: 90 minutes
- Closing & Wrap-Up: 15 minutes

## Requirements

- Make sure your demo tenant has access to Copilot Studio. The process was documented in [Step 5](https://microsoft.sharepoint.com/teams/MTTCentral/SitePages/M365-Copilot-Demo-License-Access-Now-Available-to-Trainers.aspx#step-5-add-copilot-studio-access) of the following [MTTCentral Post ](https://microsoft.sharepoint.com/teams/MTTCentral/SitePages/M365-Copilot-Demo-License-Access-Now-Available-to-Trainers.aspx)

- For the GitHub connector you will need a GitHub account. If you don't have one, you can create a free account at [GitHub Signup](https://github.com/join)

    >**NOTE**: 
    The Internal Microsoft Copilot Studio environment is not valid for the exercise, the Personal Developer Power Platfrom environment does not let you add some of the connectors of the cohack due to DLP policies.
    If you need a personal environment for other scenarios go to [link](https://microsoft.sharepoint.com/sites/Microsoft365Builders/SitePages/Copilot-Studio-Agents-SS.aspx#building-agents-in-personal-developer-environment-(self-service))
 

## Learning Objectives

This hack will help you get prepared for the PL-7008 course, by providing you with hands-on experience in creating and configuring a Copilot Studio agent tailored to assist MTT trainers. By the end of this hack, you will have a functional agent that can provide resources, answer questions, and assist with tasks related to the PL-7008 course.

Covered scenarios:
- Creating a Copilot Studio Agent
- Configuring Knowledge Sources
- Working with Tools
    - Adding MCP Server
    - Adding Connectors to GitHub
- Working with Topics
    - Creating a New Topic
    - BONUS: Use Prompt tool to create issue title
    - BONUS: Adaptive Card
    - BONUS: Post in Teams or Create Azure DevOps Work Item
- Publishing to M365 Copilot

## Success Criteria

### Challenge 1 : Create a Copilot Studio Agent

For the first challenge, you will create a Copilot Studio custom agent called "MTT Assistant".

1. Create a new agent in Copilot Studio named "MTT Assistant".
2. Provide a description for the agent: "An assistant to help MTT trainers with resources and information focused on the PL-7008 course". You can customize it later.
3. Change the Welcome Message to: "Welcome to the MTT Assistant, your go-to resource for PL-7008 training materials!".

    ![welcome](./images/welcome.png)

    > **TIP**: Explore the Topics section. https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/topics-overview
    
### Challenge 2 : Configure Knowledge Source

In this challenge, you will enhance your "MTT Assistant" agent by adding knowledge sources and tools to provide more comprehensive assistance to MTT trainers.

#### Adding Knowledge Source 

1. Download the "Trainer Prep Guide for PL-7008" PDF from the [Download Center](https://learningdownloadcenter.microsoft.com/).
2. Add it as knowledge source to your agent. It will take around 10-15 minutes to index the document. You can try next challenge while waiting.
    > **TIP**: Agents using Generative AI orchestrations leverage the descriptions of knowledge/tools/agents provided, together with the insstructions (in overview), to define the execution plan for each request.
3. Ask the following "What can you tell me about PL-7008 Labs?" to validate the knowledge source is working.

    ![knowledge](./images/knowledge.png)

### Challenge 3: Working with Tools

In this challenge, you will add tools to your "MTT Assistant" agent to enhance its capabilities and provide more dynamic responses to user queries.

>**NOTE**: 
    When tools are used, the agent may ask to setup authentication or connectors to users, to make sure they have the right permissions to access the data.

![connection manager](./images/connection-manager.png)   

#### Adding MCP Server

In this challenge you will add the Microsoft Learn MCP Server as a tool to your "MTT Assistant" agent. This MCP Server will allow the agent to access up-to-date information about Microsoft product and services, enhancing its ability to assist MTT trainers with relevant resources.

> **TIP**: No need to run the MCP locally (early phase of the product), remote MCP server is available already https://learn.microsoft.com/en-us/training/support/mcp

1. Navigate to the **Tools** section in your agent and add the neccesary information to connect to the MCP Server. 

    > **TIP**: Agents using Generative AI orchestrations leverage the descriptions of knowledge/tools/agents provided, together with the insstructions (in overview), to define the execution plan for each request.
2. Validate the tool is working by asking: "What are the service limits for Copilot Studio SharePoint knowledge sources?"

    ![tools](./images/LearnMCP.png)

3. Using **Activity** you can review the orchestration followed by the agent to answer your questions.

    ![activity](./images/activity.png)

#### Adding Connectors to GitHub

In this challenge, you will add GitHub as a tool to your "MTT Assistant" agent. This will enable the agent to access repositories and provide information about code samples, best practices, and other resources available on GitHub. For the this challenge, you will connect to a public GitHub repository related to PL-7008 course materials to ask for existing GH Issues (lab instructions reported issues).

1. Navigate to the **Tools** section in your agent and add the GitHub connector to list of all issues in the repository https://github.com/MicrosoftLearning/mslearn-copilotstudio

2. Make sure the query is made on **the name of the user**. Also **ask for user confirmation** before making any query to GitHub.

    > **TIP**: Agents using Generative AI orchestrations leverage the descriptions of knowledge/tools/agents provided, together with the insstructions (in overview), to define the execution plan for each request.

3. Validate the tool is working by asking: "Can you list the latest issues in for PL-7008 Labs?"

    >**NOTE**: if the repo has no opened issues, you can point this other public repo to test an output with issues: https://github.com/unaihuete93/MTT-Cohack-Demo/ 

![issues](./images/issues.png)

### Challenge 4: Working with Topics

In this challenge, you will enhance your "MTT Assistant" agent by using Topics. Topics allow you to create custom workflows and interactions within your agent, enabling it to provide more targeted and context-aware responses to user queries.

#### Creating a New Topic

You will create a topic that focuses on providing feedback for PL-7008 Course.

The Topic should:
1. Be named "Course Feedback"
2. Be triggered when user asks to report feedback
3. Ask user for the course number and make sure an entity called "courseNumber" is created (REGEX). If the course given by user does not follow format "PL-7008", ask user to provide a valid course number.

    ![entity](./images/entity.png)

4. Collect issue Description from user
5. WE WONT USE A TOOL TO CREATE A TICKET, just post a message in the chat with the create report information.

    ![post](./images/post.png)

#### BONUS 1 : Use Prompt tool to create issue title

You will enhance the "PL-7008 Course Feedback" topic by adding a Prompt tool to generate a concise and informative title for the feedback report based on the user's description.


#### BONUS 2 : Adaptive Card

You will enhance the "PL-7008 Course Feedback" topic by formatting the feedback report as an Adaptive Card before posting it in the chat. The Adaptive Card should include the course number, generated title, and description provided by the user.



#### BONUS 3 : Post in Teams or Create Azure DevOps Work Item

You will enhance the "PL-7008 Course Feedback" topic by adding a tool to post the feedback report directly into a Microsoft Teams channel or create an Azure DevOps work item. This will allow for better tracking and management of feedback received from users.

### Challenge 5: Publish to M365 Copilot

In this challenge, you will publish your "MTT Assistant" agent to Microsoft 365 Copilot, making it accessible to MTT trainers within your organization.


1. Navigate to the **Publish** section in your agent.
2. Follow the prompts to publish your agent to Microsoft 365 Copilot.

![publish](./images/publish.png)

#### BONUS 1: Add Suggested Prompts

You will enhance the user experience of your "MTT Assistant" agent by adding suggested prompts. These prompts will guide users on how to interact with the agent and make it easier for them to find the information they need.


## Conclusion

On this hack, you have created a custom Copilot Studio agent called "MTT Assistant" tailored to assist MTT trainers with resources and information focused on the PL-7008 course. You have successfully added knowledge sources, tools, and topics to enhance the agent's capabilities.

#### Resources

- [Copilot Studio Docs ](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Microsoft Learn MCP ](https://learn.microsoft.com/en-us/training/support/mcp)

