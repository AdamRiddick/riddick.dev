---
title: "What embedded reporting costs to run"
summary: "Two years of tuning and capacity decisions made the cost of embedded reporting much larger than the service bill. The scaling model belonged in the original platform decision."
topic: "Operations & FinOps"
takeaway: "Compare reporting platforms against the same customer workload and performance expectations. Include capacity, engineering effort and the experience at quieter times before deciding what is affordable to operate."
draft: false
publicationMonth: "2026-12"
order: 7
sketch: "reporting"
---

On one application we used Power BI Embedded for reporting. Over two years, the team spent considerable time debugging performance, maintaining the integration and trying to make the workload more efficient. Increasing capacity became the practical way to resolve the remaining performance problems, with a corresponding increase in the cost to serve.

To contain that cost, capacity was scaled down substantially outside working hours. Reporting performance then suffered for people using the application during those periods. We were paying through a combination of the service bill, engineering effort and a slower experience for customers.

Looking back, I would have given the scaling model much more weight when comparing platforms. The question was how much it would cost to keep reporting usable across the patterns of demand the application needed to support.

## The capacity decision reaches the customer

An embedded report appears inside your application. Its loading time and responsiveness become part of the experience you are asking customers to rely on. A decision to reduce reporting capacity can therefore change the service customers receive, even when the rest of the application is running normally.

Quieter periods deserve particular attention. A smaller number of people using a service can justify lower spending, but each of those people still needs enough capacity to complete their work. Fewer users might also run substantial reports. The acceptable performance target needs to be agreed before a cheaper operating schedule is treated as a saving.

Power BI Embedded provides ways to adjust capacity. Microsoft's current guidance for A-SKU capacities describes [automated resizing through APIs, monitoring alerts and runbooks](https://learn.microsoft.com/en-us/power-bi/developer/embedded/azure-pbie-scale-capacity). It also notes that resizing can involve a short interruption. The behaviour of a particular deployment depends on its capacity type, configuration and workload.

That makes the design of the scaling arrangements part of the platform assessment. Someone needs to understand when more capacity is required, how quickly the change can take effect, what customers experience while it happens and when it is safe to reduce capacity again. Automation has an implementation and operating cost of its own.

## Count the engineering time

Optimisation deserves a place in the work. An inefficient report or data model can waste resources on any platform. Microsoft's [capacity-planning guidance](https://learn.microsoft.com/en-us/power-bi/developer/embedded/embedded-capacity-planning) includes optimisation and load testing, taking account of query complexity, data models, refreshes and usage patterns.

The difficulty comes when performance work keeps returning. Each investigation uses time that could have gone towards something else. Even when an individual change helps, the combined cost can become substantial over the life of the service.

In our case, debugging, maintenance and optimisation continued over two years. I would want that effort visible when reviewing the platform's cost. A comparison based on capacity charges alone would miss much of what the teams had to carry.

There is a judgement to make about the next investigation too. What evidence suggests it will change the capacity requirement? How much time is the team proposing to spend, and what would justify continuing? If a larger capacity remains the practical answer after repeated tuning, its cost belongs in the operating forecast. The plan should give the team a point at which to reassess the arrangement.

For a review, I would bring together the service charges, engineering effort and evidence of customer performance for the same period. That allows the team to examine whether a cheaper capacity setting actually reduced the total cost of delivering the expected experience.

## Test the quieter part of the day

A useful evaluation needs to exercise the conditions under which the service will run. A report loading successfully during a demonstration tells you little about what happens when capacity changes or several customers ask for work at once.

I would take representative reports and agree what a successful interaction looks like. That includes the data involved, the work the user performs and an acceptable completion time. Then I would test the operating choices proposed for the service.

| Condition to test | Evidence I would want                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| Normal demand     | Representative users can complete their reporting tasks within the agreed expectation.         |
| A busy period     | Performance and charges are understood when concurrent work increases.                         |
| Reduced capacity  | Customers can still complete the required work during quieter hours.                           |
| Demand returning  | The service can recover the capacity it needs, with the timing and customer impact understood. |

The comparison would include refresh activity and other background work where they compete with the customer-facing workload. I would also test any scaling automation under the same conditions, including what happens if a resize fails or takes longer than expected.

## Compare the whole arrangement

An alternative with more automatic capacity management would have been worth investigating. I would have wanted options such as Amazon QuickSight and Bold Reports assessed against the reports and operating requirements we actually had. The value of that comparison would come from showing which arrangement could meet the performance target with a sustainable amount of engineering attention.

Automatic scaling still needs questions answered. What starts the increase, what limits apply, how is usage charged and what happens before the extra resources are available? A platform could make capacity management easier while creating additional work in report authoring, data integration or access control.

I would compare those responsibilities together. The reports need to provide the functionality customers require, fit the application's access model and behave acceptably under load. The team needs a workable way to diagnose failures and support changes. A lower charge in one part of the arrangement can be outweighed by work elsewhere.

For an established service, changing provider would introduce further costs. Existing reports, integrations and access rules would need assessment, and the team would need to verify the replacement before relying on it. Keeping the current platform and improving its operation may still be the better decision. That judgement needs the cost of continuing as well as the cost of changing.

In this application, the reporting choice kept creating engineering work and difficult capacity decisions long after the integration existed. Before making a similar commitment again, I would want the platform comparison to show how each option handles both busy and quiet periods, what customers experience through those changes and how much work the team must do to keep it that way.
