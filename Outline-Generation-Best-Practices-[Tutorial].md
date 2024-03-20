# Optimizing the Outline Generation Process

To optimize the output generation process it is recommended to go ahead and follow the following tutorial step by step as it explains the key issues and best strategies to use GPT-4 to produce a robust output.

## Definitions

- **Subsection**: A Subsection is the Part of the Essay that has a small gray heading style composed of all of the answers to the questions in the outline, and is the smallest generatable object. 

- **Section**: A Section is the Part of the Essay with the Large Blue Heading and is Composed of Subsections. 

### Examples (How to Identify Sections / Subsections in Markdown)

![image](https://github.com/OttomanZ/tutorial-researcharticlegpt/assets/79105382/34b833e0-ba69-4406-a6db-980ef51d71b5)

- Here the Double Hashtag <kbd>##</kbd> Means a Section and everything inside it will be a Subsection denoted by a triple hashtag <kbd>###</kbd>. Also do not worry all questions with `-` in the subsection are first researched independently in the background then combined to make the output for the subsection.  

## Controlling the Sections / Sub-Sections

When generating an output it is recommended to go ahead and ask GPT-4 the following question as seen here. This will convert your standard GPT-4 **Essay Outline** into a Robust / Easily Understandable Outline for Both Our System & Humans and allow for **fine control over each point**.

![image](https://github.com/OttomanZ/tutorial-researcharticlegpt/assets/79105382/c29ec223-09bd-4a7b-aa26-7821a73e7935)

### Prompt Template for Markdown Generation  (As Seen Above)

```
Please Convert the Following Outline into Markdown Format - Ensure you add ```markdown ``` at the start / end of it. 

[GENERATED_OUTLINE_HERE]
```

Using the following prompt template we can ask GPT-4 to generate a robust outline for us, this will also **DRASTICALLY IMPROVE THE OUTLINE IT GENERATES**. 


![image](https://github.com/OttomanZ/tutorial-researcharticlegpt/assets/79105382/614b74c7-2c34-42f3-9cf0-b984be60175b)

## Copying the Outline for Editing (i.e. Converting Subsections into Sections vise-versa)

To Copy the Outline for Editing and converting potential sub-sections into sections you can go ahead and use the Copy Button that is provided at the end of the above response as seen below. This Copy Button Will Ensure that You Only Copy the Correct Format and Nothing is Lost inside which is very important for the next step to come.

![image](https://github.com/OttomanZ/tutorial-researcharticlegpt/assets/79105382/5482ccbd-9e7f-4734-aa63-b6a541fb779b)

Once you have this part sorted out, you can then paste the selected text into <kbd>Notepad</kbd> or any other text editor program currently we will go ahead and discuss how to convert a subsection.

### Example

Take the Example of the Following Section here we want to convert Skills Diversity into a Section (Heading) of it's own and have the points be Sub-Sections (Gray Headings). Currently what will happen in the following format is that we will have a title called Board Diversity and under it we will have 3 Subsections (Gray Headings) for Skills Diversity / Gender Diversity / Other Diversity Factors. 

```
## Board Diversity Analysis (333 words)
### Skills Diversity
- Overview of the board's composition in terms of expertise and skills.
- Analysis of key skills representation like finance, legislation, retail, technology, and sustainability.
- Evaluation of the alignment between diverse skill sets and Woolworths' strategic goals.

### Gender Diversity
- Current gender breakdown of the board.
- Comparison with industry standards and governance best practices.
- Discussion on the impact of gender diversity on board performance.

### Other Diversity Factors
- Examination of racial, national, age, and disability diversity within the board.
- Relevance of diverse backgrounds in enhancing board perspectives.
- Overview of Woolworths' diversity initiatives or policies.
```

### Example (Fixed)

To Fix the Following Example We can Go Ahead and Remove the `## Board Diversity Analysis (333 words)` and add `##` (Double Hashtag) instead of triple to denote it being a Section of it's own. You may add Board Diversity your self in the word document at the end. I also recommend sometimes adding the Keyword for the Section Title You Just Removed Like `Skills Diversity of Board` but for now this will do just as good.

```
## Skills Diversity
- Overview of the board's composition in terms of expertise and skills.
- Analysis of key skills representation like finance, legislation, retail, technology, and sustainability.
- Evaluation of the alignment between diverse skill sets and Woolworths' strategic goals.

## Gender Diversity
- Current gender breakdown of the board.
- Comparison with industry standards and governance best practices.
- Discussion on the impact of gender diversity on board performance.

## Other Diversity Factors
- Examination of racial, national, age, and disability diversity within the board.
- Relevance of diverse backgrounds in enhancing board perspectives.
- Overview of Woolworths' diversity initiatives or policies.
```


### Sample Essay Output (Fixed)

![image](https://github.com/OttomanZ/tutorial-researcharticlegpt/assets/79105382/3e6e8b8a-3c89-400a-86ea-b0a73fdbafdd)


## If You Have Any Question Feel Free to Ask
