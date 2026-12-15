# Grader guide

_While the grader is the intended audience here, others are welcome to read it._

## General info

- [Responsibilities section of the job post](https://docs.google.com/document/d/1dX2MDc5Fhby8GyeKLF4rrI0RZrJAmF1LHGV2SdFIkAE/edit#heading=h.7f7yn4ehwnkz)
- [Schedule](../syllabus.md#schedule)
- In grading/Discussions:
  - We want to try giving students _just enough_ hints to figure it out without giving them the answer.
    - If they seem totally lost, direct them to [office hours](../syllabus.md#instructor-information).
  - Don't spend a _ton_ of time trying to figure out something that you don't understand; feel free to escalate to the instructor.
- For students seeking one-on-one help, direct them to [office hours](../syllabus.md#instructor-information).
  - If someone asks to meet with you specifically, you're welcome to do so, but not required.
- Notifications:
  - You may want to tweak your [Ed Discussion notification settings](https://edstem.org/us/settings/notifications).
  
- Log hours for any time you put in related to this class, including any learning you're needing to do yourself to answer questions.
- Keep an eye out for students who I should encourage to apply as a grader next term. Things to look for:
  - Being consistently helpful in the Discussions
  - Clean, well-documented solutions for the homeworks
  - Asking good questions

## Weekly cadence

Weeks end the day of class, the next one starts the day after. "Weeks" is therefore referring to the class-to-class cycle. These "weeks" may be longer than seven days if there's no lecture due to a holiday.

- While you aren't expected to attend class in general, you are more than welcome to join for [the guest lecture](../syllabus.md#schedule).
- Grading assignment submissions and releasing grades for your section
  

### [Between-class participation](../syllabus.md#participation) tracking

 [Helper notebook.](ed_helper.ipynb)

- There are five weeks of participation tracked, from [Lecture 0 through Lecture 5](../syllabus.md#schedule).
  - That last week, they should be focused on their [Final Project](../final_project.md).
- We can be fairly forgiving/generous with what counts as completion.
- Every student should have each week marked one way or the other.
- The instructor will mark participation for students that came to office hours.
- Each week is represented as a gradebook item.
  
  - Every cell for previous weeks should be filled in.
  - Mark each student that participated as `P` (present).
  - Mark those who didn't as `A` (absent).


### [Discussions](https://brightspace.nyu.edu/d2l/le/lessons/613479/topics/14095189)

- [Help page](https://edstem.org/us/help/using-ed-discussion)
- We are trying to strike a balance between students getting accurate answers quickly and encouraging students to help one another to cement their learning.
- Ensure Discussion questions have answers within [the specified timeline](../syllabus.md#communications).
  - Wait 24 hours to respond to questions that could be answered by another student, giving them a chance to do so.
    - Make sure homework questions have an answer within 48 hours, since they are time-sensitive.
    - Within 24 hours of when homework is due, answer questions as soon as possible to get students unstuck.
- Please give corrections/clarifications on student answers where necessary.
- If posts have the wrong Category, are [a Question when they should be a Post](https://edstem.org/us/help/using-ed-discussion#creating-threads) or vice versa, please fix.
- [Mark correct answers as Accepted](https://edstem.org/us/help/using-ed-discussion#accepting-answers), if they aren't already.

### Check-in meeting

- How's the workload?
- Anything you need clarification on?
- Any Discussions the instructor should jump in on?
- What came up in Discussions/assignments (common problems, etc.) that might be useful to cover in class?
- Are all cells in the gradebook filled in (through last week)?

## Assignments

It's recommended that you [create a GMail filter](https://support.google.com/mail/answer/6579) for something like `from:google.com subject:"shared with you" ("colab notebooks" OR homework)` to `Skip Inbox` so that you aren't notified every time a student shares a notebook with you.

### Checks

The following should be true for each Assignment:

- [ ] The description is a link to the assignment page on this site
- [ ] Points
    - [ ] 100 points per Assignment, except for Homework 3 and the Final Project Proposal which are 50 each
    - [ ] Percentage of the overall grade matches [the breakdown in the syllabus](../syllabus.md#assignments-and-evaluation)
- [ ] `Allow late submissions`
- [ ] Dates match [the schedule](../syllabus.md#schedule):
  - [ ] `Release Date` is the start of the course
  - [ ] `Due Date`
    - Use the start of the second section, if applicable.
  - [ ] `Late Due Date`
    - Ditto.
- [ ] `Enable manual grading`
- [ ] `Submission Methods Enabled`: `Upload` only
- [ ] It's officially ["linked"](https://support.nyu.edu/esc?id=kb_article&sysparm_article=KB0012083) from Brightspace
- [ ] It shows up in the Brightspace Gradebook properly

### Grading

[Official docs](https://guides.gradescope.com/hc/en-us/articles/22066635961357-Grading-a-Programming-Assignment#h_01HH372CKNNR01EAMQ1VS6BB7M)

- If points are deducted, explicitly state what the deductions are for.
- If you're having trouble accessing the notebook in Google Colab, make sure the URL doesn't include an `authuser` [parameter](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL#parameters).
  - If you still can't access it, let the instructor know and move on to the next submission.
- [Scoring and regrade rules](../syllabus.md#assignment-scoring)
  - These should be reflected in the Gradescope rubric for each assignment. If they don't match, let the instructor know.
- You are checking student submissions against the solutions. That said, student code/output doesn't need to look _exactly_ like what's in the solution, as long as they're doing what's asked for in each Step.
When grading, points should only be deducted based on [these criteria](../syllabus.md#assignment-scoring). Please leave comments for:
  - Point deductions, explaining what it's being deducted for
  - Feedback like "this could be done better/differently," even if there isn't a corresponding point deduction
- [How to give extensions](https://guides.gradescope.com/hc/en-us/articles/22251762857997-Extending-assignment-release-dates-due-dates-and-time-limits)
  - Grant any request for 1-2 days made before the deadline; escalate others to the instructor.
  - Set the `Late Due Date` to the original [late submission deadline](../syllabus.md#schedule) or the new due date, whichever is later.
- Solutions folder will be shared with you from Google Drive
  - If anything in the solutions seems out of date, let the instructor know.
- Plotly doesn't render in Gradescope. You'll need to download the student notebook and view in Colab or [another tool](../resources.md#jupyter-outside-this-course).
- Per Gradescope support, "Unfortunately, there isn't a way right now to assign "0" scores to all students without submissions on Gradescope. For now, the workaround would be to upload a blank/fake submission for each of the students who didn't submit anything for the assignment on Gradescope and grade those submissions with a 0 score for all questions, so that the students have a 0 on Gradescope." This is done through Manage Submissions.
- Note that you need to both `Post Grades` and [`Publish Grades`](https://guides.gradescope.com/hc/en-us/articles/22067099093517-Reviewing-Grades#h_01HRFQT3293V5J0QA8D6ZETGVJ).
- Grader will manually apply [late penalty](../syllabus.md#assignment-scoring)

### Plagiarism

See [the class policies](../syllabus.md#academic-integrity) for more details for what constitues plagiarism vs. fair use.

It isn't your responsibility to look for potential instances of cheating/plagiarism. That said, if you have suspicions of those occuring, you must report them to the instructor. Things you might notice:

- Use of a package we haven't covered in class
- Using a technique we didn't cover in class
- Multiple student submisions:
  - Being identical
  - Solving a problem in the same unusual way

### [Final Project](../final_project.md)

#### Proposals

- Students are encouraged to submit before the deadline to get feedback sooner.
  - Please provide feedback on [the proposals](../final_project/proposal.md) within four days of submission so that students can get started.
- If the proposal shows effort and follows the [format](../final_project/proposal.md#format), full credit should be given.
- Things to look for (don't spend too long on these):
  - Will their dataset answer their question?
  - Do they have a question that is objectively answerable?
  - Will it be the right level of challenge for the duration of the project and their skills, not too much, not too little?
- You will often need to provide feedback along the lines of:

  > Your question is good, but you'll probably be able to answer it in relatively few lines of code. Think about what your follow-up question(s) will be.

- Constructive feedback can be given as a reply in Ed (where other students can see). If the proposal is bad, send an email.
  - In other words, avoid embarrassing anyone.
- To indicate to a student that their proposal is good to go, mark the reply as [Resolved](https://edstem.org/help/using-ed-discussion).

#### Grading

[The Final Projects themselves are peer graded.](../final_project/peer_grading.md) We're using [Peerceptiv](https://support.nyu.edu/esc?id=kb_article&sysparm_article=KB0012161) to facilitate the peer grading. Once the peer review deadline passes:


1. Open each submission.
1. For similarity scores over 20%, look at the [report](https://guides.turnitin.com/hc/en-us/articles/23438306524173-Navigating-the-Similarity-Report).
   - Matches in data output can be ignored.
   - If it seems like there may be instances of [plagiarism](../syllabus.md#class-policies) or you're not sure, let the instructor know.
1. Calculate the median of the scores from the peers, using that as the final grade.
1. In the Gradebook, give points to the reviewer under the Final Project Peer Review.

[Scoring details.](../syllabus.md#final-project)

## [Quizzes](../quizzes.md)

- Quizzes are taken and graded in Brightspace.
- The autograder is unreliable; any question with free response needs to be checked.
- If a student takes the quiz on paper, the instructor will send you the scan. For those, enter the final score directly in the gradebook rather than grading question by question.
- The solutions doc will be shared with you. It covers all of the quizzes.
