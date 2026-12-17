# Decisions

Ten decisions that shaped the system. Each has the problem, what I tested, and what I kept.

## 1. A person decides, and the code enforces it

**Problem.** An AI system that can send can also send the wrong thing to the wrong person, and in recruiting you rarely get a second chance with a candidate.
**Decision.** Nothing sends until I send it. Every send-shaped command is blocked until I open a gate for a short window. It is a hook in the tooling, not a line in a prompt.
**Result.** The gate has blocked hundreds of send attempts, and every message that went out was one I chose.

## 2. Test the judge on the yeses, not just the nos

**Problem.** My first screening test looked perfect: the model rejected all six people a client had turned down.
**Test.** I ran it on the five people that client chose to interview. It rejected four of them.
**Decision.** Every judge is now scored on both sides, on people it has never seen. A judge that cuts everyone cannot pass.

## 3. Models rank; they don't cut

**Problem.** Even a good judge disagrees with good recruiting calls.
**Test.** I compared the judge with 3,837 of my own decisions. I kept 90% of the people it called a fit, but overruled 51% of the people it rejected, and 88% of its rejections on thin profiles.
**Decision.** The judge orders the list. I make the cut.

## 4. Every model earns its job in a head-to-head test

**Problem.** There is no best model, only a best model for each task, and price on paper is not cost in practice.
**Test.** Candidate models compete on real, labelled examples for each job.
**Result.** DeepSeek matched Claude Sonnet on fit-judging at about a quarter of the cost. Claude Sonnet is the claim critic, because it was the only model that cleared the bar. A small typed-answer model reads every reply for a fraction of a cent. Each choice is written down with the test that earned it, so a new model knows what it has to beat.

## 5. A second model checks every claim

**Problem.** Drafting models stretch the truth: a current specialty becomes "your whole career".
**Test.** I planted false claims in drafts and measured what each candidate critic caught.
**Result.** The chosen critic caught 97% of the planted lies. A cheaper model caught 23%. Every draft now passes the critic before I see it, and the check fails closed.

## 6. Read the reply, not the label

**Problem.** My CRM had 406 people marked "not interested". When I read the replies, 367 of those labels were wrong. They came from an email tool's yes-or-no tag.
**Decision.** A model now reads every reply in full and labels it, and only writes a status when it is confident.
**Result.** On a test of 80 replies, it read 1 interested person as a no, down from 9.

## 7. Tie an account to a person by proof, never by name

**Problem.** Matching a GitHub account to a person by name was wrong 18% of the time.
**Decision.** An account is linked only by proof: a link from the person's own profile, a commit made with their email, or a link back to their own site.
**Result.** The proof check gets the right person about 77% of the time, and a stranger about 3% of the time, against 18% wrong for name matching. Regression tests guard every step.

## 8. Cut what doesn't work, however clever it looks

**Problem.** I built a score to predict who was ready to leave their job, from their tenure history.
**Test.** Against what actually happened, it was barely better than a coin flip.
**Decision.** I cut it. Two plain checks replaced it: time in the current job, and when a PhD ends. The code still records why.

## 9. One agent per search, with a notebook

**Problem.** Searches stall for weeks, and context gets lost between sessions.
**Decision.** Every search gets its own agent with a written brief, the founder's bar, every rejection reason and everyone already approached.
**Result.** A search can be picked up weeks later exactly where it stopped, and the same person is never approached twice by mistake.

## 10. Log every read

**Problem.** On identical input, about a third of one judge's verdicts changed between runs.
**Decision.** Every model read is logged with its input and model, so a result can be traced and re-tested.
**Result.** Evaluations run on recorded decisions, not on memory.
