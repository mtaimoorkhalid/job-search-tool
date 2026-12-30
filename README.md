# My job search tool

I am doing my master's in Stockholm, and next to my studies I could not find the time to search for jobs properly. The jobs are spread over many platforms, and each one has its own filters. Platsbanken alone has thousands of jobs. Some jobs are not even on LinkedIn, they are only on the company's own page. I can't make a list of thousands of companies and visit their career pages every day. That is a full-time job.

So I thought, maybe I can build a tool that does this for me. It would help me find a job, and I would also learn new things while building it.

![Jobs ranked by how well they fit](images/matches.png)

*All jobs, companies and the applicant in the pictures are made up.*

## What it does

I open one page, and the new jobs are there, sorted by how well they fit me.

- It puts the jobs from different places in one list. If the same job is posted in two places, I see it once.
- It reads each ad and tells me the role, the level, the skills, and if I need Swedish.
- It compares the job with my profile and gives it a score. I can see why it got that score.
- When I want to apply, it prepares a first version of my CV and letter for that job. I check everything, change what I want, and send it myself. It never sends anything for me.

![One job, with what the ad asks for and how the score is made](images/job.png)

## What was hard

**Finding out that two ads are the same job.** The company writes "AB" after its name in one place and not in the other, the text is a bit different, and the link is different. If I am too strict, I see the same job three times. If I am not strict enough, I lose a job.

**Reading ads in Swedish and English.** Swedish puts words together, so *testutvecklare* has to be understood as test developer. And "Swedish is a plus" is not the same as "Swedish is required". I tested this part on 405 ads that I had not used to build it, and it agreed with a second reading on 91%.

**Rules or a trained model?** I started with rules that I wrote by hand. Then I trained four small models and compared them with my rules on ads they had not seen. To put the better job first, the rules were right in 69 of 100 pairs and the model in 84. I still let a new model run next to the rules for 7 days before I decide to use it.

**Not letting the AI invent things.** I use Claude to help with the CV and letter. A second check compares every number and skill in the text with what is really in my profile, and warns me if something does not match.

**Keeping it running.** It runs on my laptop, and a laptop sleeps, loses internet and restarts. It has to continue where it stopped, and tell me when something is broken.

## How it is built

```mermaid
flowchart TB
  A["Job ads"] --> B["Read the ad: role, level, skills, language"]
  B --> C["Put copies together"]
  C --> D["Score against my profile"]
  D --> E["CV and letter draft"]
  E --> F["I check and send"]
```

| Part | What I used |
|---|---|
| Backend and dashboard | Python, FastAPI, SQLite |
| Reading the ads | my own rules, and a multilingual embedding model (ONNX) |
| Small models | NumPy, trained on job ads |
| CV and letter | Claude, with my own fact check |
| Testing | more than 1,100 tests with pytest, and Playwright for the dashboard |
| Every change | GitHub Actions runs the tests, type checks and security checks |

If a new version breaks something, I can go back to the old one with one command.

## The code

The code is private, because it is made for my own job search and has my own data around it. I'm happy to talk about how it works.

Taimoor Khalid · taimoormkh@gmail.com · [LinkedIn](https://linkedin.com/in/mtaimoorkhalid)

© 2026 Muhammad Taimoor Khalid. If you'd like to use the text or pictures, please send me a message first. The details are in the [LICENSE](LICENSE) file.
