Overview: The website I've created is a static website that shows the result of the experiment: 5,200 images (200 prompts x 2 seeds x 13 settings). The experiment was ran seperately with guidance from Professor Alyssa Goodman in the FYS. 

'''
data/results.csv ──(built once)──► site/data.json       numbers: settings, prompts, scores, statistics
  + the 5,200 images           ──► site/sprites/*.webp  pictures: one strip per prompt and seed
                                           │
                                           ▼
                                   site/index.html       fetches data.json, draws everything in plain JavaScript
''''

Key Files and Contents: 
site/data.json holds every number in the website:
  - `meta`: the GPU, step count, seeds, tile size, and per-step seconds of each model.
  - `settings`: the 13 settings. Each has its `segments`, e.g. `["large", 0, 12], ["small", 12, 30]`, its cost in `seconds` and its % `saved`.
  - `groups` and `metrics`: the 6 prompt categories and 5 scores, with labels.
  - `prompts`: the 200 prompts and what each should contain.
  - `images`: per-image scores, keyed by `<prompt>_s<seed>`.
  - `summary`, `head_to_head` and `matched`: the averages and 95% ranges the charts and findings use.
site/sprites/ holds 400 .webp files for each prompt and seed. Each webp file has the same picture under all 13 settings, side by side. 
site/index.html holds all the HTML, CSS, and JavaScript in one file. At the bottom, `fetch("data.json")` loads the data into the global `D`, builds the lookup `S` (setting id → setting), and calls the render functions in order:
  - `renderStory()` writes the text sections from the data, so every number in the prose comes from `data.json`
  - `renderControls()`, `renderExplorer()` and `bindExplorer()` build the image explorer (below).
  - `renderCharts()`, `drawChart()` and `chartSVG()` draw the cost-vs-quality chart as an SVG string. `tipHTML()` fills the details panel, and `renderTable()` makes the "Show the numbers" table.

Key Design Decisions:
1. A static website instead of a Flask app.
- I chose a plain HTML/CSS/JavaScript with no server code. 
- The alternatives I considered were a Flask App that reads results.csv and computes the statistics on each request
- Why: the data doesn't change since the experiment is done. Computing on each request would require a lot of unnescary work that could have been finished before. 
- Tradeoff: to change or add a statistic I would need to rebuild data.json.

2. Precompute the numbers instead of computing them in the browser
- I made it so every number the page shows, including the 95% error ranges is computed ahead of time and stored in 'data.json'
- The alternative would have been to ship results.csv and compute averages and range in Javascript. 
- Why: the 95% ranges take 2,000 resamples per comparison. For 5 scores x 7 categories x 13 settings. That would be extremely slow in the brower. 
- Tradeoff: the page can only show comparisons I chose ahead of time. 

3. One sprite strip per prompt instead of 5,200 image files
- I made the images displayed as one '.webp' per prompt and seed with all 13 settings side by side. 
- The alternative would be 5,200 seperate image files or a sprite containing the images for every handoff.
- Why: in the explorer, the user would filp between settings for the same picture (that means I want to switch between settings for the same picture fast and not the other way around). With a strip the first view would download all 13 images at once, and every switch after the intial download is instant. 
Tradeoff: the first view of the prompt downloads all 13 pictures even if you look at one. 

4. Drawing the charts as SVG strings instead of using a chart library
- I had 'chartSVG()' build the chart as an SVG string by hand.
- The alternative would be Chart.js or D3. 
- Why: The chart is one kind of plot (dots with range bars), so I thought a library would be mostly unused. I also gained control over the step-bar colours, hover details, and didn't need outside scripts.
- Tradeoff: I wrote my own axes, tick spacking, and tooltips.

A challenge I overcame: One challenge I overcame was that switching prompt's picture was too slow. Every prompt's pictures only started loading after I clicked the image. By packing all 13 settings into one single sprite, I was able to load the next and previous prompts ahead of time which drastically reduced the time.

Looking back:
Looking back, I wish I would have more time to let visitors type their own prompt, and in the research proess, created a router that picks the best handoff for each prompt so the reader could see the efficacy of the model handoff strategy. 

AI Disclosure:
I used Claude Opus 5.5 for coding the stylesheet, giving system design advice for the clickable 13 image display, coding the graph, coding the slider, giving advice for different visual displays I wanted, writing the script that built data.json, and coding helper functions after I described the system level of what I wanted each helper function to do. 

Examples of AI Dislcosure:
1. Coding the stylesheet. I used Claude Opus 5.5 to code the stylesheet after I told it the requirements of the sectioning between points on the site, the seperation between model colours with contrasting colors, how it should create cost-representative step bars, having a board of all 13 images to compare with after consulting with my Profesosr, and how dots on the graph should be displayed with information and the cost. Claude asked me clarifying questions like what order the 13 images should be put in, how it should section the points, and the graphs specifics. I modified Claude's original interpretation of my prompt by answering these clarifying questions and then also changed the stylesheet with more prompts after I saw the final website all put together. To make sure I understood every part of the stylesheet - I left comments on my own. 
2. Fast references for HTML. While coding the HTML, I used AI to quickly reference what styles, classes, and IDs I would want to use for different HTML elements. Claude asked me what my goal was for each element I was trying to make and then gave recommendations that I mostly accepted except for a few where I reasoned that another class would be better for some helper functions down the line. 