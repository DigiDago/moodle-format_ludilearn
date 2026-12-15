Version Information
===================
Version 1.2.4
  1. Updated the activity control menu to use the Moodle 5.0+ get_cm_control_items() API, replacing the deprecated course_get_cm_edit_actions() function.
  2. Fixed the "Gamify / Not gamify" action missing from the activity edit menu on Moodle 5.x.
  3. Added Moodle 5.3 linear navigation support: sticky "Previous" / "Next" footer on activity pages.
  4. Added the linear navigation setting for the course format (Moodle 5.3+).
  5. Update CI workflow.
  6. Fixed the Avatar game element on Moodle 5.3: replaced the deprecated core/modal_factory AMD module with core/modal.
  7. Fixed the timer penalties badge position on Moodle 5.x: Bootstrap 5 no longer gives grid columns a positioning context, so .cm-timer now explicitly establishes one.
  8. Fixed Ranking game element: scores are now treated as numeric values instead of as strings before ranking.
  9. Fixed the "Invalid get_string() identifier" debugging notices in the Data registry: added the missing privacy metadata strings for the format_ludilearn_ele_user and format_ludilearn_manual tables (EN/FR).
