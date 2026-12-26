<!-- planwerk-agent: captured from b42labs/tally#110 -->

# Review Pattern: Recovery Advice That Cannot Work Where It Is Given

**Review-Area**: documentation
**Detection-Hint**: A troubleshooting bullet, mismatch paragraph, restore block or error message that names a cause or a way out; the same such text copied into several pages or steps; a way out that reads an id back from an earlier artifact, reruns a command in a new shell, or runs a command that takes an id
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a tutorial, how-to guide, runbook or error message that tells a reader what caused a failure or how to recover from it
**Sources**: b42labs/tally#110

## What to check

- Can the named cause happen in the state the reader is in at this step? Read the guard in the code for that state. Text copied from an earlier step or page carries that page's preconditions with it.
- Does this step make the call whose failure the text explains?
- Walk the way out to its end. Does it read an id or a file that is itself the stale one, so that the reader loops?
- Does the reader hold what the command takes? Say where an id comes from, or name another way.
- Does a new shell carry every setting the first run had? A missing setting can change the result without an error, so name the line of output that shows it, and check that the line does change when the setting is missing.
- When the way out makes a new id, does the text tell the reader to replace the old one before the next command reads it?

## Why it matters

A reader follows this text when something has already failed, and no test runs it. Review of the billing tutorials found a bullet that blamed the hourly tick for a concurrency error the tick could not cause there, copied into four places from a lesson where it was true. It found a recovery that read a superseded run id back out of the stale export that held it. It found advice to meter a month again "in a shell" without naming the counter sources that shell needed, right before a finalization that would have frozen the missing quantity. A revocation pointer needed an id that no command listed, and a connection-error sentence for the API stood in lessons that make no API call.
