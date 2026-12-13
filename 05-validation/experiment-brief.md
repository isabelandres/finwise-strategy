# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** Holdout Testing

**Why:** Holdout testing fits better than a standard A/B test because moving trial users past basic setup into deeper financial modeling and seeing whether that translates into trial-to-paid conversion and revenue takes time to mature across the trial and post-trial window. Keeping a small holdout group untouched gives us a cleaner baseline for revenue impact than a short-term split alone.

_____

## Hypothesis + primary metric

If we prompt trial users to build their first financial model right after basic setup for new trial users who complete basic setup, we expect to see Time to first value improves as users reach deeper core value faster.

**Primary metric:** time to first value

**Success threshold:** a 20% reduction in time to first value (measured as reaching the first financial model) within 14 days

_____

## Guardrail + read date

- **Guardrail:** basic setup completion rate must not drop by more than 3% (and support tickets must not rise)
- **Read date:** 21 days after launch (or after a full trial cycle), no earlier

_____

## Next moves

- **If it clears your threshold:** keep the improvement rolled out as the default experience (while keeping the small holdout group untouched until post-trial revenue impact is confirmed) and test the next funnel step toward trial-to-paid conversion
- **If it doesn't:** check if the change hurt our guardrail metrics or added friction, then test a clearer mechanism to speed up model creation (such as a guided starter template, a shorter flow, or better timing) or drop the idea

_____

