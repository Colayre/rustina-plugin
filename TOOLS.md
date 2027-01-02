# Tools

What each tool on `https://rustina.app/mcp` can do:

- **Read** looks and changes nothing.
- **Write** changes your own garage.
- **Sensitive write** reaches another person or the public, such as a message,
  an offer or a listing, or deletes something for good. Your assistant should
  ask you each time.

The `show_` tools draw their answer in the conversation, in an assistant that can
do that. `load_pictures` is used by what they draw, not by the assistant.

| Tool | What it does | Kind |
| --- | --- | --- |
| `get_garage_overview` | Garage overview | Read |
| `get_account` | Garage settings | Read |
| `update_settings` | Change garage settings | Write |
| `list_choices` | Cars, collections and projects by name | Read |
| `search_garage` | Search the garage | Read |
| `look_up_vin` | Look up a VIN | Read |
| `send_feedback` | Send feedback about Rustina | Sensitive write |
| `list_notices` | Notices from Rustina | Read |
| `ask_for_another_look` | Ask for another look at a notice | Sensitive write |
| `list_cars` | List cars | Read |
| `get_car` | A car's details | Read |
| `get_handoff` | Choose history for a buyer | Read |
| `create_handoff` | Make a one-use handoff code | Sensitive write |
| `revoke_handoff` | Cancel a handoff code | Sensitive write |
| `preview_handoff` | Preview a seller's history | Read |
| `accept_handoff` | Add the seller's car and history | Sensitive write |
| `get_car_timeline` | A car's timeline | Read |
| `list_car_parts` | A car's parts | Read |
| `get_car_spending` | A car's spending by year | Read |
| `add_car` | Add a car | Write |
| `update_car` | Change a car | Write |
| `update_car_sale` | Correct a car's sale | Write |
| `set_car_archived` | Archive a car or bring it back | Sensitive write |
| `set_car_sharing` | Share a car's page | Sensitive write |
| `list_collections` | List collections | Read |
| `get_collection` | A collection's cars | Read |
| `add_collection` | Add a collection | Write |
| `update_collection` | Change a collection | Write |
| `list_car_records` | A car's records | Read |
| `list_reminders` | What is coming due | Read |
| `add_maintenance` | Add a maintenance record | Write |
| `update_maintenance` | Change a maintenance record | Write |
| `add_color` | Add a color | Write |
| `update_color` | Change a color | Write |
| `add_history_entry` | Add a history entry | Write |
| `update_history_entry` | Change a history entry | Write |
| `add_fill_up` | Add a fill-up | Write |
| `update_fill_up` | Change a fill-up | Write |
| `add_value` | Add a value | Write |
| `update_value` | Change a value | Write |
| `add_reminder` | Add a reminder | Write |
| `update_reminder` | Change a reminder | Write |
| `complete_reminder` | Mark a reminder done | Write |
| `list_projects` | List projects | Read |
| `get_project` | A project's details | Read |
| `add_project` | Start a project | Write |
| `update_project` | Change a project | Write |
| `add_task` | Add a project task | Write |
| `update_task` | Change or finish a task | Write |
| `reorder_tasks` | Reorder a project's tasks | Write |
| `list_parts` | List parts | Read |
| `get_part` | A part's details | Read |
| `find_listings_for_part` | Find a part for sale | Read |
| `add_part` | Add a part | Write |
| `update_part` | Change a part | Write |
| `install_part` | Install a part on a car | Write |
| `remove_part` | Take a part off a car | Write |
| `list_photos` | List photos | Read |
| `get_photo` | Look at a photo | Read |
| `add_photo` | Add a photo | Write |
| `add_print_review_photo` | Add a photo of a finished print | Sensitive write |
| `update_photo_caption` | Caption a photo | Write |
| `reorder_photos` | Reorder photos | Write |
| `list_documents` | List documents | Read |
| `get_document` | Open a document | Read |
| `add_document` | Attach a document | Write |
| `rename_document` | Rename a document | Write |
| `get_print_file` | Download a print file | Read |
| `add_print_file` | Add a file to a print plan | Write |
| `read_import_file` | Read records from a file | Read |
| `import_records` | Save many records at once | Write |
| `search_print_plans` | Search 3D print plans | Read |
| `list_print_tags` | Tags on print plans | Read |
| `get_print_plan` | A 3D print plan | Read |
| `add_print_plan` | Publish a 3D print plan | Sensitive write |
| `update_print_plan` | Change a 3D print plan | Sensitive write |
| `search_print_requests` | Parts members want printed | Read |
| `get_print_request` | A requested part | Read |
| `add_print_request` | Ask for a part | Sensitive write |
| `update_print_request` | Change a requested part | Sensitive write |
| `set_print_request_vote` | Vote for a requested part | Sensitive write |
| `set_print_request_making` | Say you are designing a requested part | Sensitive write |
| `get_print_maker` | A maker of print plans | Read |
| `review_print_plan` | Review a printed plan | Sensitive write |
| `set_print_request_answer` | Give a plan for a requested part | Sensitive write |
| `search_listings` | Search the marketplace | Read |
| `get_listing_filter_options` | What the marketplace has | Read |
| `get_listing_terms` | How many can be for sale | Read |
| `get_listing` | A marketplace listing | Read |
| `create_listing` | Put a car or part up for sale | Sensitive write |
| `update_listing` | Change a listing | Sensitive write |
| `renew_listing` | Renew a listing | Sensitive write |
| `withdraw_listing` | Take a listing down | Sensitive write |
| `mark_listing_sold` | Mark a listing sold | Sensitive write |
| `set_sold_page` | Keep or remove a sold page | Sensitive write |
| `set_saved` | Save a listing or print plan | Write |
| `list_saved_searches` | Saved searches | Read |
| `save_search` | Save a marketplace search | Write |
| `set_search_alerts` | Turn a search's alerts on or off | Write |
| `list_conversations` | Marketplace messages | Read |
| `get_conversation` | Read a conversation | Read |
| `message_seller` | Write to a seller | Sensitive write |
| `offer_to_seller` | Make an offer on a listing | Sensitive write |
| `send_message` | Reply in a conversation | Sensitive write |
| `send_offer` | Send an offer in a conversation | Sensitive write |
| `answer_offer` | Accept or decline an offer | Sensitive write |
| `mark_conversation_read` | Mark a conversation read | Write |
| `set_conversation_block` | Block or unblock someone | Sensitive write |
| `report` | Report content or a person | Sensitive write |
| `show_garage` | Show the garage | Read |
| `show_cars` | Show the cars | Read |
| `show_car` | Show a car | Read |
| `show_car_timeline` | Show a car's history | Read |
| `show_car_spending` | Show a car's spending | Read |
| `show_reminders` | Show what is coming due | Read |
| `show_listings` | Show marketplace listings | Read |
| `show_listing` | Show a marketplace listing | Read |
| `load_pictures` | Load pictures for a drawn answer | Read |
| `delete_item` | Delete something for good | Sensitive write |
