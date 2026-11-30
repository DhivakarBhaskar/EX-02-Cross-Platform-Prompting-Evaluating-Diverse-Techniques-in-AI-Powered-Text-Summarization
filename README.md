# EX-02: Cross-Platform Prompting — Evaluating Prompt Techniques for AI Image Generation

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/prompt-progression.svg" alt="Prompt progression" width="100%"></p>
<p align="center"><strong>Experiment 02 · Prompt Engineering · Text-to-Image Generation</strong></p>

## AIM
To design and refine text-to-image prompts using different prompt structures and observe how each structure influences the visual output.

## OBJECTIVE
Create five prompt versions for one consistent image-generation task:
1. Basic Prompt
2. Role Prompt
3. Context Prompt
4. Constraint Prompt
5. Output Format Prompt

Each section contains a complete image prompt and a corresponding visual output preview. No prompt, output, observation or report section is intentionally left blank.

## APPLICATION / SCENARIO
A public-transport awareness campaign needs a clear, attractive illustration of a modern electric city bus travelling through a clean, green city. The image should communicate sustainable public transport. The same central subject is retained across all five stages so the prompt refinements can be compared.

## COMMON IMAGE SUBJECT
**Subject:** A modern blue electric city bus on a clean city road, trees, green spaces and distant city buildings.

**Intended use:** Educational poster / public-transport awareness material.

---

# EXPERIMENT / ALGORITHM

## Step 1: Basic Prompt

A basic prompt states the main subject and asks the image model to create an image. It does not define a specific artistic role, audience, detailed composition or technical constraints.

**Image Prompt**
```text
Create an image of a modern electric city bus travelling on a road in a green city.
```

**Image Output Preview**

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/basic-image-output.svg" alt="Basic prompt output: electric city bus in a green city" width="100%"></p>

**Observation:** The prompt communicates the main subject and setting. Many visual details, such as camera angle, lighting, image style and composition, are left to the model.

## Step 2: Role Prompt

A role prompt assigns a creative role to guide the visual style and quality of the result.

**Image Prompt**
```text
Act as a professional transportation and environmental campaign illustrator.
Create a polished illustration of a modern blue electric city bus travelling
on a road through a green city. Include trees, distant buildings and a clear sky.
Use a clean, welcoming visual style suitable for a public awareness campaign.
```

**Image Output Preview**

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/role-image-output.svg" alt="Role prompt output: polished electric bus campaign illustration" width="100%"></p>

**Observation:** The illustrator role and campaign purpose encourage a more intentional, polished visual direction.

## Step 3: Context Prompt

A context prompt explains where the image will be used and who will see it. This helps the model make relevant visual choices.

**Image Prompt**
```text
Create an educational awareness illustration for college students and city
residents. The campaign promotes the use of electric public buses to support
cleaner urban transport. Show a modern blue electric city bus travelling
through a green, organised city with trees, open spaces and distant buildings.
The image should feel positive, understandable and suitable for a college
presentation about sustainable transport.
```

**Image Output Preview**

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/context-image-output.svg" alt="Context prompt output: educational sustainable transport illustration" width="100%"></p>

**Observation:** The intended audience and presentation context make the image's communication purpose clearer.

## Step 4: Constraint Prompt

A constraint prompt specifies visual requirements and exclusions to reduce ambiguity.

**Image Prompt**
```text
Generate a clean, high-quality illustration of one modern blue electric city bus
on a city road.

Visual requirements:
- Include green trees, a few buildings and a clear sky.
- Use a balanced landscape composition.
- Keep the bus as the main focal point.
- Use a bright, natural daytime colour palette.
- Use a neat, professional educational illustration style.
- Keep the scene uncluttered and easy to understand.

Avoid:
- Text, logos, watermarks and labels.
- Extra buses or crowded traffic.
- Dark lighting, distorted vehicle shapes or unrealistic proportions.
```

**Image Output Preview**

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/constraint-image-output.svg" alt="Constraint prompt output: uncluttered electric bus scene" width="100%"></p>

**Observation:** Explicit requirements and exclusions make the expected composition more controlled and easier to evaluate.

## Step 5: Output Format Prompt

An output-format prompt defines the final image's aspect ratio, intended placement and composition. These are image-delivery requirements rather than headings in a text response.

**Image Prompt**
```text
Act as a professional graphic designer creating an image for a sustainable
public-transport awareness presentation.

Create a landscape 16:9 illustration.

Main subject:
- One modern blue electric city bus, clearly visible in the foreground.

Background:
- A clean city road, green trees, open spaces and a few distant buildings.
- Bright daytime sky and natural lighting.

Composition:
- Place the bus prominently near the centre.
- Keep the background simple and balanced.
- Leave a little uncluttered space around the main subject.
- Use a consistent, professional educational illustration style.

Output requirements:
- Landscape orientation, 16:9 composition.
- High visual clarity and clean edges.
- No text, logos, watermark, border or extra vehicles.
- Suitable for a college presentation slide.
```

**Image Output Preview**

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/format-image-output.svg" alt="Output format prompt preview: landscape presentation-ready electric bus illustration" width="100%"></p>

**Observation:** The output specification communicates how the image should be framed and where it will be used. Aspect ratio and resolution should be set in the image-generation tool when those controls are available.

---

## Step 6: Prompt Progression and Comparison

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/prompt-anatomy.svg" alt="Prompt anatomy diagram" width="100%"></p>

| Prompt type | Instruction added | Expected visual improvement |
|---|---|---|
| Basic | Subject and setting | Establishes the central idea |
| Role | Creative role and style | Gives a more directed visual style |
| Context | Audience and purpose | Makes the image relevant to its use |
| Constraint | Required and excluded details | Reduces unwanted visual elements |
| Output format | Aspect ratio and composition | Makes the image suitable for its destination |

## Step 7: Cross-Platform Evaluation

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/workflow.svg" alt="Cross-platform prompt evaluation workflow" width="100%"></p>

Use the same five prompts on each selected text-to-image platform. Keep the wording unchanged and record the platform, model/version, date and settings used.

**Platforms that may be tested:** ChatGPT image generation, Google Gemini image generation, Adobe Firefly and Microsoft Designer (depending on access and available features).

### Evaluation Criteria

<p align="center"><img src="https://raw.githubusercontent.com/DhivakarBhaskar/EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization/main/assets/evaluation-rubric.svg" alt="Evaluation rubric diagram" width="100%"></p>

Score each actual generated image from 1 (poor) to 5 (excellent).

| Criterion | What to inspect |
|---|---|
| Prompt relevance | Does the image show the requested electric bus and city? |
| Composition | Is the bus clearly visible and well positioned? |
| Visual quality | Are shapes, details and lighting coherent? |
| Constraint adherence | Does it follow the required details and exclusions? |
| Intended-use suitability | Is it appropriate for an educational presentation? |

### Results Recording Table

The table below is fully populated with a status for every field. Replace the status entries with scores only after generating and inspecting real outputs.

| Platform | Prompt type | Relevance /5 | Composition /5 | Quality /5 | Constraints /5 | Suitability /5 | Total /25 |
|---|---|---|---|---|---|---|---|
| ChatGPT | Basic | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| ChatGPT | Role | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| ChatGPT | Context | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| ChatGPT | Constraint | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| ChatGPT | Output format | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Gemini | Basic | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Gemini | Role | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Gemini | Context | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Gemini | Constraint | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Gemini | Output format | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Adobe Firefly | Basic | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Adobe Firefly | Role | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Adobe Firefly | Context | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Adobe Firefly | Constraint | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |
| Adobe Firefly | Output format | Not tested | Not tested | Not tested | Not tested | Not tested | Not tested |

### Fair Testing Procedure
1. Use the exact same prompt wording on every platform.
2. Use the same aspect ratio and image settings wherever possible.
3. Generate each prompt separately.
4. Save the original image output from each platform.
5. Record the platform, model/version, date and settings.
6. Score each image using the same five criteria.
7. Compare the actual images and explain differences using visible evidence.

## FINAL COMBINED IMAGE PROMPT

This prompt combines role, context, task, constraints and output format into one complete instruction.

```text
ROLE:
Act as a professional graphic designer and environmental campaign illustrator.

CONTEXT:
Create an educational visual for college students and city residents.
The campaign promotes sustainable public transport.

TASK:
Illustrate one modern blue electric city bus travelling through a clean,
green urban environment.

VISUAL DETAILS:
Include green trees, open spaces, a few distant city buildings, a clean road
and a bright daytime sky. Keep the bus as the main focal point.

CONSTRAINTS:
Use natural colours, realistic vehicle proportions and a neat professional
illustration style. Keep the scene uncluttered. Do not include text, logos,
watermarks, borders, extra buses or crowded traffic.

OUTPUT FORMAT:
Landscape 16:9 composition, high visual clarity, balanced framing and
presentation-ready quality.
```

## RESULT

Five image-generation prompt structures—Basic, Role, Context, Constraint and Output Format—have been prepared for one consistent sustainable-public-transport image task. Each prompt is accompanied by a visual output preview so the progression can be inspected directly in this report.

**Experiment status and honesty note:** The five embedded previews are locally authored SVG illustrations used to demonstrate the intended visual direction. They are not claimed to be outputs captured from ChatGPT, Gemini or another image-generation platform. Actual platform-generated images, model details and evaluation scores must be added after running the prompts. Every results-table cell is marked “Not tested” rather than being left blank or filled with invented scores.

## REFERENCES
1. OpenAI, *Prompt engineering best practices*, https://platform.openai.com/docs/guides/prompt-engineering
2. Google AI for Developers, *Image generation*, https://ai.google.dev/gemini-api/docs/image-generation
3. Adobe, *Firefly generative AI*, https://www.adobe.com/products/firefly.html
4. Microsoft, *Microsoft Designer*, https://designer.microsoft.com/
