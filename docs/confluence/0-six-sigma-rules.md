# QuickBite Six Sigma rules

QuickBite is a fictional home cloud kitchen network for a demo. These are the critical-to-quality (CTQ) limits the Manager dispatches by. Each line is a rule; a delivery outside it is a defect.

Delivery: delivered within 30 minutes of the order.
Dispatch: rider and food meet at the kitchen within 5 minutes of each other.
Prep: the home kitchen is ready within its quoted time plus 5 minutes.
Batching: a second order on the same trip adds at most 8 minutes.
Drop-off: handover at the door within 5 minutes of arrival.

Packaging and gear: hot food always goes in an insulated bag; in rain every bag has a rain cover.
Control: the delivery time chart uses 3-sigma limits and the Western Electric rules. A kitchen outside its prep rule gets a Jira work item for its owner.
