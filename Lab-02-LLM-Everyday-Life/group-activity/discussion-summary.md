# Discussion Summary

## Problem

As discussed in Lab Sheet 2, the group explored the Plastic Problem. This centres around the conflict between wanting to behave in an environmentally friendly way and opting for the easiest option which is often single use. Compared to re-usable alternatives, single use items are commonly available and there may not be instant gratification for students who opt for less plastic.

EcoReward recognises and incentivises behaviour that actively reduces plastic usage, rather than simply offering points for engagement and/or non-consumption.

## Design decisions

Five main design decisions are included in the final design:

1. Students’ student ID will be used as a login and so students can recognise and log on to their EcoReward account.
2. Students gain points for behaviour that reduces plastic, such as using a re-usable cup, refilling a bottle, purchasing non-plastic packaging and returning re-usable items.
3. There is a standardised points system. Rather than an LLM determining points, a set principle is used to allocate them.
4. Students can track their points and there is also a suggested estimation for the quantity of plastic that has been saved.
5. An LLM can act as an Eco Assistant. It can offer personalised advice, clarify why points have been allocated and review students’ behaviour.

These decisions are elaborated upon in the final slides and script. Unfortunately the initial prompts given to the LLM and a history of interactions are not included within the source material. Consequently, neither has been fabricated nor is it possible to determine which LLM responses influenced which design decision.

## Important discussion

### Verification

Whilst a student’s student ID can be scanned to recognise their account, this alone cannot validate that a re-usable cup has been used or that an item has been returned. The presentation script proposes that staff and/or cameras/scans could be utilised to validate behaviour. Again, these are potential, but not tested or analysed, validation techniques. An appropriate and secure validation procedure must be in place.

### Equity

The scheme should not unfairly affect those students who find it difficult to carry re-usable goods, have poor access to refill points or shop at non-participating outlets. Thus, consideration must be given to both what behaviour should be rewarded and where this can occur across the campus. None of these points are addressed in the prototype.

### Privacy

By using a student’s student ID, behaviour can be personalised. Only data essential to the points system should be gathered. Furthermore, students should be informed as to how this data is used and who can view it. Likewise, only behaviour data is required by the LLM to effectively advise students.

### Assessing impact

Although the mock-up indicates 31 plastics items have been saved, it does not state how this would be determined. A functioning system must implement a uniform approach to estimating plastic savings and ensure that this accurately reflects behaviour change. As with the campus credits, the values shown are for example only.

### Continuing to sustain the reward

Whilst the visual representation of campus credits demonstrates what is being gained from behaviour, further discussion would be required to determine point value, reward provision, redemption procedures and the effect on participating outlets.

## General reflections

The design has a well-structured user experience and a straightforward motivating element. Divorcing the LLM from the points allocation is the most effective design decision. This prevents potentially variable text generation from affecting the uniformity of points allocation. Nevertheless, the LLM can enhance the scheme by clarifying points allocations and analysing behaviour to provide valuable advice.

Primarily, this discussion has illustrated that an attractive mock-up does not automatically equate to a successfully functioning product. Further exploration is required into areas including validation, equity, privacy, assessing effect and sustaining rewards. Ideally, student and campus outlet engagement with the check-out procedure could then be analysed. Particular attention should be given to the validation of re-usable behaviour.