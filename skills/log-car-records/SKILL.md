---
name: log-car-records
description: Turn a receipt, invoice, logbook page, spreadsheet or spoken note into records on the right car in Rustina. Use when someone wants work, fuel, parts or paperwork for a classic car written down.
---

# Log car records

1. Find the car with `list_choices`. If more than one could be meant, ask.
2. Read what was given.
   - A spreadsheet, or a file with many rows: use `read_import_file`, show the rows and anything wrong in them, then save the ones the person agrees to with `import_records`.
   - A receipt, a photo or a few words: work out the date, what was done, the odometer reading, the cost and who did it.
3. Look before adding. `list_car_records` shows whether the work is already there, and `list_reminders` with the car's id shows whether a reminder was for it.
4. Save it with the tool that fits:
   - Work that a reminder was for: `complete_reminder` with `logMaintenance`, which files the work and moves a repeating reminder on. Do not also use `add_maintenance`.
   - Other work: `add_maintenance`. Fuel: `add_fill_up`. A show, damage, storage or a registration: `add_history_entry`. Paint: `add_color`.
   - A part that was bought: `add_part`, then `install_part` if it went on the car.
5. For a maintenance import, offer to file the work against a project on that car and to set the next service date. On Pro, offer to keep the paper itself with `add_document` on the returned maintenance record. If that fails, retry only the attachment.
6. Say what was saved, with its date and cost, and link the car's page.

Count each cost once. If a receipt covers a part and the labor to fit it, put the part's price on the part and the labor on the maintenance record, not the total on both.

Leave out what the paper does not say. Ask when the year of a date, the reading or the total cannot be read.
