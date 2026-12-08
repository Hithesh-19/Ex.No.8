## Exp 8: Reproducing an Image Using Prompts for Image Generation

# Date : 08/12/2026
# Reg. No. 212225040129

## Aim:
To demonstrate the ability of text-to-image generation tools to reproduce an existing image by crafting precise prompts. The goal is to identify key elements within the image and use these details to generate an image as close as possible to the original.

## Procedure:
1.	Analyze the Given Image:
○	Examine the image carefully, noting key elements such as:
■	Objects/Subjects (e.g., people, animals, objects)
■	Colors (e.g., dominant hues, contrasts)
■	Textures (e.g., smooth, rough, glossy)
■	Lighting (e.g., bright, dim, shadows)
■	Background (e.g., outdoor, indoor, simple, detailed)
■	Composition (e.g., focal points, perspective)
■	Style (e.g., realistic, artistic, cartoonish)
2.	Create the Basic Prompt:
○	Write an initial, simple description of the image. For example, if the image shows a landscape, the prompt could be "A serene landscape with mountains and a river."
3.	Refine the Prompt with More Detail:
○	Add specific details such as colors, mood, and time of day. For example: "A serene landscape during sunset with purple mountains, a calm river reflecting the colors of the sky, and a few trees along the shore."
4.	Identify Style and Artistic Influences:
○	If the image has a particular style (e.g., impressionist painting, realistic photography, minimalistic), include that in the prompt. For example: "A serene landscape in the style of a watercolor painting with soft, blended colors."
5.	Adjust and Fine-tune:
○	Refine the prompt further by adding specific instructions about elements like textures, weather conditions, or any other distinctive features in the image. For example: "A serene landscape during sunset with purple mountains, a calm river reflecting the colors of the sky, a few trees along the shore, and soft, pastel tones in the clouds."
6.	Generate the Image:
○	Use the crafted prompt to generate the image in a text-to-image model (e.g., DALL·E, Stable Diffusion, MidJourney).
7.	Compare the Generated Image with the Original:
○	Assess how closely the generated image matches the original in terms of colors, composition, subject, and style. Note the differences and refine the prompt if necessary.
## Tools/LLMs for Image Generation:
●	DALL·E (by OpenAI): A text-to-image generation tool capable of creating detailed images from textual prompts.
○	Website: DALL·E
●	Stable Diffusion: An open-source model for generating images from text prompts, known for its flexibility and customizable outputs.
○	Website: Stable Diffusion
●	MidJourney: A popular AI tool for generating visually striking and creative images based on text descriptions.
○	Website: MidJourney
## Instructions:
1.	Examine the Given Image: Study the image to understand its key features—objects, colors, lighting, composition, and any stylistic choices.
2.	Write the Basic Prompt: Start with a simple description of the primary elements in the image (e.g., "A sunset over a mountain range").
3.	Refine and Add Details: Improve the prompt by incorporating specifics like colors, shapes, textures, and style (e.g., "A sunset over purple mountains, with a golden sky and a calm river flowing through the valley").
4.	Use the Selected Tool: Choose an image generation model (e.g., DALL·E, Stable Diffusion, or MidJourney) and input the refined prompt.
5.	Iterate and Adjust: If the initial result isn't quite right, adjust the prompt further based on the differences observed between the generated and original image.
6.	Save and Document: Save the generated image and document your prompt alongside any observations on how the output compares to the original.
## Deliverables:
1.	The Original Image: Provided image for reference.
2.	The Final Generated Image: The image created using your refined prompt.
3.	Prompts Used: The text prompts created during the experiment.
4.	Comparison Report: A report highlighting the differences and similarities between the original and generated images, along with any adjustments made to the prompt.

# AI Image Generation Experiment – Mountain Landscape

## 1. Project Overview

This project demonstrates how Artificial Intelligence (AI) image-generation models can recreate an image using detailed text prompts.

The experiment involves analyzing an original reference image, developing a basic prompt, refining the prompt with additional visual details, and generating a similar image using an AI image-generation model.

The generated image will then be compared with the original reference image to evaluate similarities and differences in composition, colors, lighting, textures, and artistic style.

**Objective:** To understand how prompt engineering influences the quality and accuracy of AI-generated images.

---

## 2. Original Image

The reference image depicts a beautiful mountain landscape during sunrise or sunset.

### Image Description

The image contains:
- Green mountain ranges and hills.
- A rocky cliff covered with green grass and vegetation.
- Thick white and gray fog flowing between the mountains.
- A bright golden sun near the horizon.
- Blue sky with orange, yellow, and pink clouds.
- A narrow winding road running through the valley.
- Natural lighting with a combination of warm and cool colors.

**Original Image:** 
<img width="7372" height="4392" alt="v2osk-1Z2niiBPg5A-unsplash" src="https://github.com/user-attachments/assets/c22bfe69-9d9a-421d-b49b-e9be8489985c" />

---

## 3. Image Analysis

The original reference image was analyzed based on the following visual characteristics.

### 3.1 Objects and Subjects
- Large mountain ranges.
- Green grassy hills.
- Rocky cliffs.
- Thick clouds and fog.
- A winding road.
- The sun near the horizon.

### 3.2 Colors
The dominant colors include:
- Green: Mountain vegetation and grass.
- Blue: Clear portions of the sky.
- Orange and yellow: Sunlight and illuminated clouds.
- White and gray: Fog and clouds.
- Dark brown and gray: Rocky mountain surfaces.

### 3.3 Textures
- Rough and uneven rocky surfaces.
- Soft and smooth fog.
- Natural grass and vegetation.
- Fluffy cloud formations.
- Detailed mountain slopes.

### 3.4 Lighting
- Natural sunrise or sunset lighting.
- Bright golden sunlight near the horizon.
- Soft shadows across the mountains.
- Warm illumination on the clouds.
- Atmospheric lighting caused by fog.

### 3.5 Background
The background consists of a large mountain valley covered with clouds and fog. The sky displays a combination of blue, orange, yellow, and gray colors.

### 3.6 Composition
- Wide landscape composition.
- Mountain ranges occupy the middle and background.
- A rocky grassy cliff is positioned in the foreground on the left.
- The sun is positioned toward the upper-right portion.
- A winding road enters from the lower-right portion.
- Fog creates depth between the mountain ranges.

### 3.7 Artistic Style
The image has a photorealistic landscape photography style with cinematic lighting, natural colors, atmospheric depth, and high environmental detail.

---

## 4. Basic Image Generation Prompt

The first step is to create a simple prompt describing the main elements of the reference image.

### Prompt 1 – Basic Prompt

```text
A beautiful mountain landscape with green hills, rocky cliffs, thick clouds, fog, a winding road, and a golden sunset in the background.
```

### Output:
<img width="1344" height="756" alt="Gemini_Generated_Image_svqtrvsvqtrvsvqt" src="https://github.com/user-attachments/assets/ab42a458-7735-4f4f-9b5d-718d5a9c6cda" />
<br>

### Purpose

This prompt describes the primary objects and overall environment without including many additional details.

---

## 5. Refined Image Generation Prompt

The basic prompt is improved by adding details about colors, lighting, textures, atmosphere, and composition.

### Prompt 2 – Refined Prompt

```text
A breathtaking mountain valley during sunset, featuring lush green hills, rugged rocky cliffs covered with grass, and thick white fog flowing between the mountain ranges. A narrow winding road runs through the valley. The golden sun shines near the horizon, illuminating dramatic clouds with warm orange, yellow, and pink colors against a soft blue sky. Natural vegetation, realistic rock textures, atmospheric fog, cinematic lighting, and a peaceful scenic atmosphere.
```

### Output:
<img width="1344" height="756" alt="Gemini_Generated_Image_vudnipvudnipvudn" src="https://github.com/user-attachments/assets/375007c1-2b76-4025-b763-c00ee6047c48" />

<br>

### Improvements
- Added specific mountain and landscape details.
- Included the position and appearance of the sun.
- Added warm sunset colors.
- Described the fog and cloud formations.
- Included the winding road.
- Improved the atmospheric and cinematic appearance.

---

## 6. Final Optimized Image Generation Prompt

The final prompt includes detailed instructions to recreate the original image as closely as possible.

### Prompt 3 – Final Prompt

```text
Create an ultra-realistic, high-resolution landscape photograph of a dramatic green mountain valley during golden-hour sunrise or sunset.

The composition should feature a large rugged mountain range extending across the left and middle background, with lush green slopes covered in natural grass and vegetation. In the left foreground, include a prominent rocky cliff with rough, detailed stone textures and a flat grassy top.

Thick layers of white and gray mist should flow naturally over the mountain ridges and descend into the valley, partially covering the distant peaks.

Position a bright golden sun near the horizon in the upper-right portion of the image. Surround the sun with dramatic clouds illuminated by warm orange, golden yellow, and subtle pink tones, contrasting beautifully with the soft blue sky.

Include a narrow gray winding road entering from the bottom-right corner and curving naturally through the green valley toward the distant hills.

Maintain realistic mountain textures, detailed grass, natural atmospheric fog, soft shadows, dramatic cloud formations, and beautiful golden-hour lighting.

Use a wide panoramic landscape composition with natural proportions, realistic depth, balanced exposure, photorealistic details, and professional landscape photography aesthetics.

The overall atmosphere should feel peaceful, majestic, cinematic, and natural.

Avoid cartoon effects, artificial-looking colors, excessive saturation, buildings, people, and unnecessary objects.
```

### Output:
<img width="1344" height="756" alt="Gemini_Generated_Image_2m3ju2m3ju2m3ju2" src="https://github.com/user-attachments/assets/d74aff19-86ef-4e6f-b437-e4630c6d93f4" />

<br>

### Expected Result

The generated image should closely resemble the original reference image in:
- Mountain arrangement.
- Green landscape.
- Rocky foreground cliff.
- Fog distribution.
- Golden sunlight.
- Cloud colors.
- Winding road.
- Overall photographic composition.

---

## 7. Image Generation Tool

The refined prompt can be used with any of the following AI image-generation platforms.

| AI Tool | Website |
|---|---|
| DALL·E / OpenAI Image Generation | https://openai.com |
| Stable Diffusion | https://stability.ai |
| Midjourney | https://www.midjourney.com |

### Recommended Tool

OpenAI Image Generation (DALL·E) can be used to generate the landscape image directly from the final optimized prompt.

### Image Generation Procedure

1. Open the selected AI image-generation platform.
2. Copy the final optimized prompt.
3. Paste the prompt into the image-generation input.
4. Generate the image.
5. Examine the generated result.
6. Compare it with the original reference image.
7. If necessary, modify the prompt and generate another image.
8. Save the final generated image in the project folder.

---

## 8. Generated Image

The final AI-generated image will be stored in the project repository.

<img width="1344" height="756" alt="Gemini_Generated_Image_2m3ju2m3ju2m3ju2" src="https://github.com/user-attachments/assets/a3adf6dc-f472-42b3-a5d9-1c752dbc9f47" />

---

## 9. Comparison Between Original and Generated Images

The original and generated images will be compared based on their visual characteristics.

| Comparison Criteria | Original Image | Expected Generated Image |
|---|---|---|
| Main Subject | Mountain valley | Mountain valley |
| Landscape | Green mountains and hills | Green mountains and hills |
| Foreground | Rocky grassy cliff | Rocky grassy cliff |
| Sky | Blue sky with warm clouds | Blue sky with warm clouds |
| Lighting | Natural golden-hour lighting | Golden-hour lighting |
| Fog | Thick fog between mountains | Atmospheric mountain fog |
| Road | Winding road on the right | Winding road on the right |
| Colors | Natural green, blue, orange, and yellow | Similar natural color palette |
| Texture | Realistic rocks and vegetation | Detailed realistic textures |
| Style | Photorealistic landscape photography | Photorealistic landscape photography |

### Similarities

The generated image is expected to share the following characteristics with the original:

1. Both images feature a beautiful mountain landscape.
2. Both contain green hills and rocky mountain surfaces.
3. Both include thick fog surrounding the mountains.
4. Both feature golden sunlight near the horizon.
5. Both contain warm-colored clouds against a blue sky.
6. Both include a winding road through the valley.
7. Both use a wide landscape composition.

### Possible Differences

The generated image may differ from the original in the following aspects:

1. Exact mountain shapes and positions.
2. Distribution and density of fog.
3. Position and brightness of the sunlight.
4. Shape and arrangement of clouds.
5. Road curvature and perspective.
6. Grass and rock texture details.
7. Overall color saturation and contrast.

*Note: These are expected differences. The actual similarities and differences should be documented after generating the image.*

---

## 10. Prompt Refinement and Iteration

Prompt engineering is an important part of AI image generation.

If the generated image does not closely resemble the original, the prompt can be modified.

### Possible Adjustments

**If the mountain structure is different:**

Add:
```text
Maintain large rugged mountain ridges on the left and middle background, with a deep green valley extending toward the right.
```

**If the fog is missing:**

Add:
```text
Include thick white and gray atmospheric fog flowing over the mountain ridges and partially covering distant peaks.
```

**If the sunset colors are incorrect:**

Add:
```text
Use warm golden sunlight with orange and yellow illuminated clouds against a natural blue sky.
```

**If the road is missing or incorrectly positioned:**

Add:
```text
Include a narrow gray winding road entering from the bottom-right corner and curving through the valley.
```

**If the image looks artificial:**

Add:
```text
Use natural photographic lighting, realistic environmental textures, accurate landscape proportions, and subtle natural colors. Avoid excessive saturation and artificial visual effects.
```

---

## 11. Observations

The following observations will be recorded after completing the image-generation experiment.

1. The basic prompt describes the general subject but may not reproduce all the visual details.
2. The refined prompt provides additional information about colors, lighting, and environmental features.
3. The final optimized prompt provides more detailed instructions about the composition, objects, textures, and artistic style.
4. Detailed prompts can help guide the AI model toward the intended visual result.
5. AI-generated images may still contain differences from the original reference image.
6. Repeated prompt refinement can help improve the generated result.

---

## 12. Conclusion

This experiment demonstrates the role of prompt engineering in AI-based image generation.

By analyzing the original mountain landscape and gradually improving the text prompt, it is possible to guide an AI image-generation model toward producing a visually similar image.

The experiment highlights the importance of describing objects, colors, lighting, textures, background, composition, and artistic style when creating effective prompts.

It also demonstrates that generating accurate images requires experimentation, observation, and continuous prompt refinement.

**Final Outcome:** An AI-generated mountain landscape inspired by the original reference image, along with a documented analysis of the prompts and visual comparison.

---
