# CMP 128 – Computer Science I (Java)

## Weeks 6–7, Lab 1: Shipping Charges, Calories Burned, and Sum of Numbers

**Blackboard item:** Lab Assignment 3, Week 6 & 7 Activities.

Read **Assignment 3.docx** in Blackboard Ultra before starting. It contains the full prompts, rules, and any sample input or output. If this guide and the handout differ, follow the Blackboard handout.

### Learning Objective

Practice selection, count-controlled loops, and input validation.

### Java Starter Files

Keep the supplied Java source files in the repository root. The filenames below match the starter files; follow any class and file names explicitly required by the Blackboard assignment.

#### Problem 1: `ShippingCharges.java`

Ask for the package weight in kilograms and the shipping distance in miles. Accept only weights **greater than 0 and no more than 20 kg**, and distances **from 10 through 3,000 miles**. Display the charge using the following rates per 500 miles. The handout does not specify how to round a partial 500-mile segment.

| Package weight | Rate per 500 miles |
| --- | ---: |
| Up to 2 kg | $1.10 |
| Over 2 through 6 kg | $2.20 |
| Over 6 through 10 kg | $3.70 |
| Over 10 through 20 kg | $4.80 |

#### Problem 2: `CaloriesBurned.java`

Use a loop to display calories burned after **5, 10, 15, 20, 25, and 30 minutes**. Use a rate of **3.6 calories per minute**.

#### Problem 3: `SumOfNumbers.java`

Ask for a positive integer and do not accept a negative value. Use a loop to add each integer from **1 through the entered number**, inclusive. Display the sum.

### Review Your Work

Check a weight-tier boundary, an invalid shipping input, the first and last treadmill rows, and a small integer you can sum by hand.

Complete [AI-Use-Report.md](AI-Use-Report.md) and follow the [AI Use Policy](AI-Use-Policy.md). Use Copilot for hints and debugging guidance, not to write the solution.

### Getting Started

1. Open this starter repository and select **Use this template → Create a new repository**.
2. Choose your personal GitHub account, name the repository `LastName-FirstName-CMP128-Week06-07-Lab01`, and set it to **Public**.
3. Clone your **own** repository, not the instructor’s starter repository. Open the folder in Visual Studio Code or the Java IDE specified in class.
4. Complete the assignment and test all Java programs.

### GitHub Submission

Verify that `origin` points to your own repository. Commit and push your completed `.java` files. Run these commands one at a time from your repository:

```bash
git status
git add .
git commit -m "Complete Weeks 6–7, Lab 1"
git push origin main
```

Open your repository on GitHub and confirm that your latest Java files appear. Keep the Word document, screenshots, and personal information in Blackboard, not in the public repository.

### Blackboard Ultra Submission

Submit one Word document named `LastName_FirstName_CMP128_Week06-07_Lab01.docx` containing:

- Student’s name
- Course and section number
- Week and lab number (Blackboard Lab Assignment 3)
- Special instructions or comments about running the programs
- Problems encountered, including what runs and where a program still has problems
- Complete Java source code
- Input screenshots, if applicable
- Output screenshots
- Completed GitHub Copilot Use Report
- Link to your public GitHub repository

Submit the Word document through Blackboard Ultra by the deadline. **A GitHub upload alone does not count as submitting the lab.**
