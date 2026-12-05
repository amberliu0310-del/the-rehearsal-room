# Final polishing change log

Baseline: GitHub commit `bed46cd89791379a613d3f1d132ccf94c5f761d3`.

## Narrative text

The desktop Word file and the earlier upload named The Rehearsal Room(2).docx have the same SHA-1, `e6e16e6a283ed1613e00058287137a641bd6d8ce`. The title page records 2,289 words. The Selected Script was checked section by section. In the tables, “Word exact” means the string follows the submitted Word text, including the apparent slips “an huge” and “The lights down.” The website separates speaker names and dialogue visually and retains its existing titles and controls.

| Source key | Previous | Revised | Basis |
|---|---|---|---|
| `play.casting[0].options[0][2]` | No rush. We can start there. | We can start there. | Website only |
| `play.casting[0].options[2][1]` | Settling into a life that feels familiar. | Getting used to the life I have now. | Website only |
| `play.casting[4].options[3][2]` | All right. We’ll look ahead. | All right. Let’s see what comes next. | Website only |
| `play.scenes.search.opening[0]` | Late at night. Two emails await a reply: an offer from a company you've always wanted to join, and a project that interests you but promises no steady income. Both require a reply by midnight. | Late at night. Two emails await a reply: an offer from a company you've always wanted to join, and a project that interests you but promises no steady income. Both need to reply by midnight. | Word exact |
| `play.scenes.search.closing[0]` | The lights dim. Nobody knows where these emails will take you. | The lights down. Nobody knows where these emails will take you. | Word exact |
| `play.archive[0]` | Behind the curtain is a huge archive. Some scripts have yellowed; others smell of fresh paper. They are numbered, not sorted by age, career or success. | Behind the curtain is an huge archive. Some scripts have yellowed; others smell of fresh paper. They are numbered, not sorted by age, career or success. | Word exact |
| `play.archive[2]` | The Director: Mostly. The performers left them behind. | The Director: They're stories of other performers. You can read whichever one you like. | Word exact |
| `play.utility[3]` | The Director: Hmm... Most people forget the part about paying the bills. | The Director: Hmm...Most people forget the part about paying the bills. | Word exact |
| `play.mirrorReplies[3][0]` | I did not need one. | I didn't need one. | Website only |
| `play.fixed.hook` | You've been playing a role your whole life. Have you ever read the script? | You know exactly when to smile or when to keep quiet. But have you ever actually read the script? | Word exact |
| `render.js`, enter control | Enter the theater | Enter the theatre | Website only, British spelling |
| `render.js`, skipped letter | *(no neutral line)* | We can start with a scene. See how it feels. | Website only, no inferred traits |
| `render.js`, archive comparison | *(no threshold explained)* | Open two different scripts to compare their shared lines. | Website only, comparison requirement |

The proposed replacements for the selected **desire** answer, the letter about roads not taken and the Director's **needn't** wording were checked against the Word file. Those passages retain the author's wording. The remaining website-only lines were reviewed across casting feedback, letters, masks, all scenario outcomes, archive perspectives, mirror responses and generated reflections. Existing phrasing was kept where it already fit.

## Functional changes

- `engine.js` and `render.js` now preserve the state from before a recorded decision when going back. Choosing again no longer creates a duplicate performance.
- Changed casting answers clear dependent performance, comparison and value state. Reader-entered writing and deliberately retained fragments are preserved. All-skipped casting gets a neutral letter and a scene picker.
- The two mutually exclusive email offers point to each other while unused. Other paths still use an available alternative. When all choices have been performed, the page stays blank.
- A custom spoken line applies to a single performance. A line kept private is labelled as unspoken in the export. The mirror's explicit silence choice is recorded separately from a reply.
- Comparing shared lines now requires two distinct archive scripts. The existing fictional labels remain visible on the stories.
- The epilogue's Rehearse Again confirms and starts a clean run. Act II's Perform Again keeps the first performance and adds a rehearsal. Explicitly saved progress is still available through Resume.
- Resume validates scene, choice, performance and archive fields throughout the stored history. Invalid snapshots do not enter the renderer.
- The source, offline build, tests and instructions were refreshed. The build no longer overwrites the script export with the retired draft.
