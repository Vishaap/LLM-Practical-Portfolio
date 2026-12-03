# Lab 02 – AI in Everyday Challenges: EcoReward

**Laboratory activity:** AI in Everyday Challenges  
**Assigned challenge:** Group 6 – The Plastic Problem  
**Product concept:** EcoReward

## Objective

To explore an everyday challenge faced by students by using a LLM as a product-development partner. Our group was assigned the Plastic Problem and developed EcoReward, a campus-based concept intended to make choosing reusable and plastic-free options more attractive. The lab sheet required a product concept and name, key features, a target user and a visual prototype or mock-up.

## The problem and our response

Students may want to reduce their use of single-use plastic, but disposable cups, bottles and food containers are often convenient. Our presentation identified two further barriers: reusable choices can take extra effort, and students may not receive an immediate benefit for choosing them.

EcoReward responds by linking verified plastic-saving actions to EcoPoints. The intention is to make the benefit visible at the point of choice and allow students to exchange accumulated points for a campus reward.

![The problem addressed by EcoReward](screenshots/02_problem.png)

## Product concept

EcoReward is a reward system based on student-IDs, implemented for participating campus entities. The proposed user journey has four stages: a student scans their ID, the selected low-plastic action is verified, EcoPoints are added to the student's balance, and the student can redeem an available reward.

The intended users are university students who purchase drinks, food or other items on campus and have an opportunity to choose a reusable or plastic-free alternative.

![EcoReward user journey](screenshots/03_solution_flow.png)

## Main features and points rules

This includes components such as student ID recognition, verification of eligible actions, a fixed points schedule, a visible points balance and reward redemption. The presentation assigns points as follows:

| Action shown in the presentation | EcoPoints |
|---|---:|
| Use a reusable coffee cup | +5 |
| Refill a reusable water bottle | +3 |
| Choose plastic-free packaging | +4 |
| Return a reusable food container | +5 |
| Buy a single-use plastic bottle | 0 |
| Do not attend campus / no recorded action | 0 |

The design principle is that points should represent plastic avoided. A purchase of a single-use plastic bottle does not earn points, and no points are awarded simply for not participating. The detailed product specification is in [activity-outcomes.md](group-activity/activity-outcomes.md).

![EcoPoints rules](screenshots/04_ecopoints_rules.png)

## Visual prototype and evidence

A checkout and account mock-up is shown by the supplied presentation. It shows a student ID being scanned, a reusable cup selected, +5 EcoPoints being awarded and an account screen displaying 145 EcoPoints, 31 items of plastic avoided and $5 campus credit.

These numbers are illustrative values shown in the mock-up. They are not measurements from a live system, user trial or environmental impact assessment. The presentation demonstrates the proposed interface and sequence, rather than a functioning product.

![EcoReward visual prototype](screenshots/05_visual_prototype.png)

The major decisions and further concerns are discussed in [discussion-summary.md](group-activity/discussion-summary.md) and the group record is in [group-members.md](group-activity/group-members.md).

## Where the LLM fits

The prodcut we propose includes an LLM-powered Eco Assistant with three user-facing functions:

- **Personal tips** based on a student's recorded activity, such as suggesting a refill station.
- **Point explanations** that explain why an action earned points or why a single-use plastic purchase earned zero.
- **Weekly summaries** that turn recorded activity into a short progress update.

The points themselves are calculated using fixed rules, not by the LLM. This keeps reward decisions consistent and makes them easier to explain. The proposed LLM role is shown in slide 6.

![Proposed role of the Eco Assistant](screenshots/06_llm_role.png)

## Observations and learning outcomes

The biggest strength of the concept is the direct conversion of an action to a visible reward. The points table makes the incentive understandable, while the checkout mock-up shows how feedback could be delivered immediately after an action.

The main unresolved design issue is verification. Scanning an ID connects an action to a student account, but the scan alone cannot prove that a reusable cup or container was used. The supplied script mentions staff confirmation or a camera/scan check at the point of use as possible approaches; neither is developed or tested in the mock-up. A real implementation would need to select and test a practical method.

The idea also raised questions about student data, prevention of duplicate claims and the cost of funding rewards. The prototype does not answer these implementation questions. They would need to be considered before a campus trial.

From this activity, I learned that an LLM can help with early product development and with designing a conversational support feature, but it should not automatically be responsible for every decision in an AI-enabled product. For EcoReward, fixed rules are more suitable for calculating points, while an LLM can help explain the rules and communicate progress. Distinguishing a visual prototype from a working, tested system as well as identifying what would still need to be verified before implementation are a few others things I acquired along the way.

## References and supporting material

- PUSL3205, *Lab Sheet 2 – AI in Everyday Challenges*, Group 6 – The Plastic Problem.
- PUSL3205, *Enhanced Practical Assessment Brief 2026–27*.
- *EcoReward – Group Presentation* (six slides, supplied group artefact).
- *EcoReward – Presentation Script* (three presenters, supplied group artefact).

The portfolio evidence consists of screenshots taken from the supplied presentation. No live prototype, user testing data, environmental measurements or prompt-by-prompt LLM conversation record was supplied, so none is presented as completed evidence.
