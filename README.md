Title and Summary: Image Model Re-routers.

This project was started in the First Year Seminar class "What Can AI Do Now, Really?" by Professor Alyssa Goodman. Our central question was whether image model hand-offs could reduce compute while maintaing similar quality levels. 

While we explore the frontier of AI capabilities, it's also important to understand how to most efficiently and effectively use those capabilities. We know that using only larger models consistently yields higher quality results at higher costs while using only smaller models (trained with less parameters) cost less and result in worse images. Given this intuition, how can we find a medium that creates high quality images without the sky-high costs?

Diffusion models make an image by starting from random noise and removing a little of it at each step. We use 30 steps. The early steps set the layout and the later steps refine detail. We had a big model (**SDXL base 1.0**, 2.6B-parameter UNet) and a smaller, faster one (**Segmind SSD-1B**, about 35% less time per step) split those 30 steps. One model stops after step *k* and hands its in-progress image to the other. We tried both orders: small-to-big and big-to-small. We ran 200 prompts in 6 categories, 2 seeds, and 13 settings, for 5,200 images, and scored them on five automatic metrics.

My submission is a single web page that lets me browse all 5,200 images side by side and see how much quality goes down per the amount of costs that go down. It also has graphs that display all the data. 

Video: https://youtu.be/dvcudP2NmHM

Requirements: Python 3 and a web browser. 

Setup: This folder already has everything.
- site/index.html (the page)
- site/data.json (every number on the page)
- site/sprites/*.webp  (the 5,200 images)

Configuration: None

Running: 
1. type "python -m http.server 8781 --directory site" into the terminal
2. open up http://localhost:8781 and you should see the website
3. also available at https://aaronh-e.github.io/image-rerouter/ 

Using:
1. How to compare images: 
- Pick a prompt category from the six options, a prompt from the drop-down list, and the handoff you want to see in comparison to the big model's 30 step image.
- Pick a seed (two different random starting points) from the two options
- Swipe using the slider to compare the differences between the two images. The image on the left of the slider is the left setting. THe image on the right of the slider is the right one. 
- Click on any of the 13 pictures on the 13 picture grid below to put it on the right. The grid is structured so that the pictures in the same column cost the same (they have the same amount of big model and small model steps). The scores of each image are also compared against the big model doing all 30 steps. 
2. How to analyze the data:
- Pick a quality metric from the five options and a prompt category from the seven options (6 prompt categories + all prompts).
- Interpet the graph through the axes. The Y axis represents the quality metric with a baseline being the big model doing all 30 steps. A higher point on the Y axis represents an image that scored higher on that quality benchmark and vice-versa for a lower point. The X axis represents the cost in GPU per Seconds where points to the left are more costly and points to the right are less costly.
- Hover over a dot to see the handoff setting of the dot, the cost of the image generated for that handoff setting, more detailed intrepretations of that point of the graph with specific numbers, and an evaluation for the image based on if the quality meaningfully differed for the cost decrease.
- Pick another graph from the grid of six prompt-specific graphs to analyze that graph's data.
3. Connect with us on linkedin: 
Click on the links at the bottom to connect with us!

Location of files: 
README.md           this file
DESIGN.md           techincal tour
site/index.html     the website - HTML, CSS, and Javascript
site/data.json      precomputed results (settings, prompts, per-image scores, summary statistics)
site/sprites/       a .webp strip classified prompt and seed, holding a picture for all 13 settings
data/results.csv    the raw data from the experiment (5,200 rows) that built data.json