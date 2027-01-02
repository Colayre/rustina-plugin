---
name: plan-car-work
description: Say what classic cars in Rustina need next and turn it into a plan, such as getting a car ready for spring, a show, a long drive or winter storage, or starting a restoration.
---

# Plan car work

1. Start with `get_garage_overview` for everything overdue or due soon. When the person only asks what is due, `show_reminders` draws the list with a button to mark each one done. For one car, use `get_car`, `list_reminders` with its id, and `list_car_records` for maintenance.
2. Answer first with what is overdue, then what is due soon, with dates and readings. Say what each rests on: a reminder, a record, or general advice about cars of that age.
3. For a season, a show or a trip, compare the records with what such a car usually needs, and name the gaps, such as no brake fluid change on record. A gap in the records is not proof that the work was not done, so say "not on record".
4. Offer to save the plan, and save only what the person agrees to:
   - One job that comes round again: `add_reminder`, by date, by reading or both.
   - Several jobs: `add_project`, then an `add_task` for each, in the order to do them.
   - Parts to buy: `add_part` with the status Wanted.
5. For a project already under way, `get_project` shows its tasks and its spending against the budget.

Give no torque figure, fluid capacity or part number from memory as if it were a fact. Point to the car's service manual, or say where the figure comes from. For brakes, steering, fuel and lifting a car, say when a mechanic should check the work.
