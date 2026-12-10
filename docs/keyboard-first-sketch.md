# Keyboard-first sketch checklist

**Proposed workflow.** This checklist supports SK-06 and REL-05 in the [roadmap](../ROADMAP.md). It is based on desk review of the [proposed architecture](architecture.md). No Blender integration, assistive technology, or user sessions were tested.

Use a keyboard-reachable sketch panel with a visible focus outline and a persistent status area. Tab moves between controls, arrow keys move inside the focused list, and Enter opens or activates the focused item. These are proposed interactions for Design RFC review. Verify key ownership in Blender before choosing bindings.

| Action | Keyboard path and focus | Success feedback | Failure feedback | Cancel and return |
| --- | --- | --- | --- | --- |
| Enter a dimension | Tab to Dimensions, use arrows to choose an entity, then press Enter to focus the value field. The row identifies the entity and unit. | Apply the value and return focus to its row. Show “Width set to 30 mm” and a dimension label with the new value. | Keep focus in the field. Show “Enter a positive length in mm” beside the value and identify the error in the status area. | Cancel returns to the dimension row and restores the last committed value. Show “Edit canceled. Width is 25 mm.” |
| Inspect remaining degrees of freedom | Tab to Sketch status and activate Remaining movement. Use arrows to select a free motion. Show the selected entity name. | Show “2 movements remain” and list both motions in words. Mark the selected motion in the viewport with a labelled arrow. | Show “Movement unknown. Solve the sketch again.” Keep focus on the status item and replace any stale count with “Unknown.” | Close inspection and return focus to Sketch status. Clear the temporary marker. |
| Locate a conflicting constraint | Tab to Diagnostics, choose a conflict with arrows, then press Enter. Focus the named constraint row or its list of affected entities. | Show “Conflict: Width and Equal length” with a text label on both rows and an outline around the selected entity. | Show “Constraint could not be located. Refresh diagnostics.” Focus stays in Diagnostics and the unavailable row carries a text label. | Cancel returns to the diagnostic row and restores the previous selection. No constraint is edited. |
| Repair a broken reference | Tab to the broken reference in Diagnostics and activate Repair. Select a named candidate from a list, preview it, then Tab to Apply. | Show “Reference repaired: Left edge” and label the affected dimension. Return focus to the repaired row. | Keep Apply unavailable and explain “Two edges match. Select one to preview.” Keep the original reference and focus the candidate list. | Cancel discards the tentative reference and returns focus to the original diagnostic. Show “Repair canceled. Reference still needs attention.” |
| Cancel a preview | Tab to the visible Cancel Preview button and press Enter. Offer Escape only where host key handling permits it. | Clear the preview and return focus to the operation that opened it. Show “Preview canceled. The last committed edit is still applied.” Remove the preview badge and dashed outline. | If the committed view cannot be restored immediately, show “Preview discarded. Reloading the last committed view.” Keep focus on a reachable recovery control and mark the display as stale until it refreshes. | If a confirmation is needed before discarding input, Escape or Keep editing closes that dialog and returns focus to Cancel Preview. The preview stays marked as tentative. |

These signals pair text with visible focus, labels, outlines, or icons with adjacent text. They require no hover or exact viewport pick. A preview stays separate from the committed revision, and a late result after cancellation must leave the restored display alone (CORE-06 and SOL-06). Reference repair follows the existing proposed requirement to report ambiguity and let the user choose explicitly (SOL-03).

## Questions for Blender integration testing

- Can users reach, leave, and return to the proposed sketch controls by keyboard in each supported Blender version and keymap? Check conflict with host Tab, Enter, and Escape behavior.
- Does focus stay visible and scroll into view with magnification, high contrast, and a narrow panel? Check when two entities share the same label.
- Can users read error and result text after focus changes, including with the platform assistive technologies the integration intends to support?
- Does cancel restore the correct focus and committed display during a slow solve, after an editor switch, and after the user opens another document?
- Can a user locate a conflicting entity or choose a reference using only its name and position in the list? Test the proposed wording with participants only after obtaining consent.

Use those results to choose bindings, diagnostic focus behavior, and preview cancellation rules in the Design RFC. This checklist makes no conformance or compatibility claim.
