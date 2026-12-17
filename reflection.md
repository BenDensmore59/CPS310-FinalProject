## 1. Project Summary

Which three features did you choose?

What does each feature do in your final project?

I chose ingredient searching, randomly selected meal, and grocery list for my implemented functions. Each feature works exactly how they sound. You can search through all the recipes by a partial-non-case sensitive search. Randomly selected meal will return a random meal from recipes.json. The grocery list returns all of the ingredients with duplicate ingredients being added together to reduce redundancy. 

---

## 2. Feature Challenge

Which feature was the most difficult to implement?

What specifically made it challenging?

Ingredient searching since it required the most work and considered a little more logical thinking. Like if it was better to have the search function implemented with partial search.

---

## 3. Git Workflow

Identify one branch and one pull request that best represent your development process.

What work happened there, and why did you separate that work from `main`?

I used a separate feature branch for all of the implemented functions. I like separating the work from main for commit history readability

---

## 4. Commit Quality

Identify one commit from your history that you think is especially good.

What makes it a useful commit?

The commit that added CI into the repo. I had to commit an updated file immediately after since I messed up the workflow file, but that's what makes it useful.

---

## 5. Testing Confidence

Which test gives you the most confidence in your project?

Why?

The ingredient searching tests. They're well structured, have a clear defined name, and test the desired functionality correctly.

---

## 6. Testing Curveball

Your entire test suite passes, but a user reports that one of your features is broken.

How could both things be true?

Perhaps the feature logic is broken rather than the test actually being correct. The test only means something if it correctly tests the logic.

---

## 7. Regression

Describe one bug, mistake, or unintended behavior that your tests caught during development.

What test exposed it?

Non applicable

---

## 8. Docker

What problem does your Docker setup solve that `requirements.txt` alone does not?

Docker packages the whole application with a defined environment which is doing more than just installing the program dependencies.

---

## 9. Docker Curveball

Your project works correctly on your computer but fails inside Docker.

What are two things you would investigate first, and why?

I'd investigate requirements.txt to see if all dependencies the program runs on are present. Then I'd check the files in the docker image to see if the correct files are being copied. 

---

## 10. Continuous Integration

Explain what happens from the moment you push a commit to GitHub until your GitHub Actions workflow finishes.

The workflow sets up python, installs dependencies, runs the test suite, then provides the check if all is green. 

---

## 11. CI Curveball

What does a green CI result prove about your project?

What does it **not** prove?

A green CI result tells me the teste suite passes. It doesn't tell me that the program functionality is correctly implemented, just that the test suite correctly tests the functions. 

---

## 12. AI-Assisted Development

Describe one AI suggestion you accepted or adapted during the project.

How did you verify that the suggestion was appropriate?

I accepted partial search for ingredient searching indifferently since I wasn't sure if the function would run best with it, but I liked the end product so I chose to keep it. 

---

## 13. AI Judgment

Describe one AI suggestion that you rejected, changed significantly, or would not trust without further verification.

Why?

I wouldn't trust AI to modify anything in the project without personally verifying the logic and files modified. I didn't run into any problem that AI generated.

---

## 14. Security & Privacy

Identify one security or privacy risk you checked for in your project.

What did you do to reduce that risk?

I made sure not to commit unnecessary files to the repo using .gitignore and .dockerignore for the docker image build. 

---

## 15. Professional Handoff

Imagine another developer clones your repository tomorrow and you are unavailable to help them.

What parts of your repository would help them understand, run, test, and continue the project?


Running the program to test the functionality and viewing the tests would be helpful for understanding the logic the program is built on.

---

## 16. Final Self-Assessment

What part of the project are you most proud of?

If you had one additional week, what would you improve first and why?

I'd add more functionality to the project but the overall well structured version control history is my favorite part. 