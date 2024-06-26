> [!NOTE]
> Decisions stated here are not final <br />
> The project is in its early stages <br />
> Changes will be made as we progress 

## Auto Captioning
**What is OpenDiffusion's auto-captioning project about?**

The goal of this project is to enable anyone to easily create captions of images and contribute to our dataset, or use the captions for their own purposes.

**Technical Approach**

We're fine-tuning Google's PaliGemma Vision Language Model to handle a wider range of content, with Microsoft's Florence-2-Large as a secondary option. Our goal is to enable high-quality, detailed captions with minimal hallucination, while ensuring the models can run on a variety of hardware and platforms.

**Why these models?**

We chose PaliGemma and Florence-2-Large because they produce excellent captions without excessive hallucination, and are relatively small in size. This makes them accessible to a broader range of contributors and hardware configurations. Additionally, their smaller size allows our auto-captioning tools to be run on platforms that offer free GPU compute, such as Google Colab and Kaggle.

**Why not use larger Vision-Language Models (VLMs)?**

At the moment, we're not focusing on larger VLMs because, in our specific use case, bigger doesn't necessarily mean better. By fine-tuning smaller VLMs like PaliGemma and Florence-2, we can achieve better performance on captioning, even outperforming larger models with good enough data. This approach also enables more people to contribute to the project.

## Data collection

**Dataset Development**

Our dataset will be a diverse collection of image captions, sourced from various models, tools, and human contributors. Once our submission website is live, we'll be able to gather even more data from the community, further enriching our dataset.

### External datasets list

We maintain a list of potential external dataset to review and use at this page:

[Existing datasets links](https://github.com/OpenDiffusionAI/wiki/wiki/dataset__external_datasets)