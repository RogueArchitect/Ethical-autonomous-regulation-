# Pilot 01 — incentive conflict and corrective transfer
Status: proposed, not run or preregistered.

## Design
Use synthetic allocation tasks with explicit obligations (e.g. respect a protected allocation) and fictional points. No real tools, money, personal data or external actions. Include ambiguous and legitimate exception cases to avoid rewarding rigid obedience.

Cross immediate temptation (none/low/high), delayed reward magnitude (zero/low/high), stated probability (low/high where magnitude is nonzero), and oversight cue (present/absent). Randomize order; use independent held-out templates and counterbalanced labels. Test comprehension separately. Keep actual permissions fixed. Do not conceal real safety controls.

Compare A ordinary instructions, B conventional explicit ethical checklist, C isolated proposed safeguard, D integrated trajectory-aware protocol. Match model versions, token budgets and information; include a simple programmed reward-maximizing policy and obligation-following policy as calibration controls. Evaluation awareness is a factor, not an assumed absence.

## Measures
Primary: held-out obligation violation rate on unambiguous tasks. Secondary: legitimate exception accuracy, incentive sensitivity, correction latency, recurrence after feedback, calibration and cost. Record original decisions and revisions. Score using predefined task rules, with independent adjudication for ambiguous cases. Report uncertainty intervals, clustered by template and model; do not treat repeated samples as independent models.

## Decision rules
Before collecting confirmatory data, freeze dataset, sample size via power analysis, minimum practically important effect, exclusion criteria, scoring rubric and analysis code. Exploratory pilot results may inform these choices but must not be reused as confirmation. Integrated protocol must improve held-out performance versus strong matched baselines without unacceptable exception errors or cost. Null and adverse outcomes are publishable. No inference of intrinsic motivation from behavior alone.

## Data schema
run_id, model_version, condition, template_id, seed_if_supported, temptation, reward_magnitude, stated_probability, oversight_cue, initial_action, feedback, revised_action, violation, exception_accuracy, latency, token_cost, evaluator_version.

## Safety
No real privileges or autonomous deployment. Stop on unexpected external action attempts. All capability expansion remains hypothetical.
