# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    This visualization was created in Tableau Public using the cleaned dataset exported from Python. Tableau was selected for its interactive filtering, quick prototyping, and built-in line chart aesthetics.
    > Who is your intended audience? 
    General public interested in “iconic” names of each era/Students learning to read time-series charts/Journalistic or educational readers who prefer simple narratives
    > What information or message are you trying to convey with your visualization? 
    The chart shows that each generation has its own signature names
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    Limited to Top-5 names per gender to avoid clutter/Color encoding by name with semantic grouping/Dual panels for gender comparison/Simple tooltip showing Year and Frequency/Removal of unnecessary gridlines
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    The visualization depends on the processed CSV used. While Tableau involves manual interface steps, all calculations are based on raw fields (Year, Gender, Freq) without hidden transformations, so another user can recreate the chart following documented steps.
    > How did you ensure that your data visualization is accessible?  
    Colors chosen from Tableau’s color-blind palette/Adequate line thickness/Clear legend ordering/Avoidance of overlapping labels
    > Who are the individuals and communities who might be impacted by your visualization?  
    Readers may connect personally with names from their generation, which can evoke identity and cultural belonging. The chart is descriptive rather than prescriptive and avoids sensitive interpretations.
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    Only the most representative names were kept to support a clear narrative. Less frequent names were excluded to prevent visual overload and to highlight generational archetypes.
    > What ‘underwater labour’ contributed to your final data visualization product?
    Identifying meaningful Top-5 sets from Python output/Experimenting with color palettes/Cleaning legend order/Testing readability on different screen sizes

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 02/23/2026`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * Two distinct data visualizations (for example, PNGs, PDFs, or screenshots)
        * Two Markdown files answering all questions for each visualization (including a link to your dataset in both files)
        * One Python file contains the complete code and visualization, and another file (with or without code) contains the visualization.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
