# Changelog
## Iteration - Refine Match Copywriting for Nastia Persona
- Copy Changes: Updated `MOCK_HOSTS` in `mock.ts` to enrich the AI recommendation reasons (`aiReason`), `relationship`, `commonTrait`, and `complementary` text. The new copy emphasizes the internet operations persona, adding more relatable and humorous expressions (e.g. "加班后的精神慰藉", "去去班味", "人体盆栽").
- Copy Changes: Tweaked the default icebreaker message in `Matched.tsx` to sound more like a colloquial, relatable internet operations worker.
- Routing Changes: Updated `prototype-route.json` to correctly encode the new default icebreaker message in the chat navigation URLs for the prototype flow.

## Iteration - Switch User Perspective to Nastia
- Logic Changes: Updated `MOCK_HOSTS` in `mock.ts` to swap Nastia's identity with "VD大王的亲妈". The new logged-in user is Nastia.
- Logic Changes: Updated all mock AI reasons, event titles, and system messages across all hosts to adapt to the new user perspective (Nastia, the internet operator).
- UI Changes: Changed the user avatar to Nastia's avatar in `Matched.tsx` and `Received.tsx`.
- UI Changes: Updated default Icebreaker and Acceptance chat templates in `Matched.tsx` and `Chat.tsx` to sound like Nastia.
- UI Changes: Updated sent event author name and avatar in `Chat.tsx` to match Nastia.
- Routing Changes: Rebuilt `prototype-route.json` to reflect the new AI-generated event titles, rewritten chat templates, and Nastia's perspective.
## Iteration - Add Tooltip to Liner Entry
- UI Changes: Added a TikTok-style black & red tooltip ("遇见与你直播同频的TA") above the floating fire icon on the `Home` page (`/home`), sharing the same bounce animation and click action as the main entry button.
## Iteration - Fix Chat History Overwrite Bug & Copy Update
- UI Changes: Changed the title of the event acceptance preview modal in `Chat.tsx` from "确认回复话术" to "回应TA的邀请".
- Bug Fixes: Fixed a bug in `Chat.tsx` where manually sending a text message would overwrite URL `searchParams` and erase previous chat history (like the system prefilled message or LIVE Event invitation). Manual messages are now safely appended to a `localMessages` state.
## Iteration - Fix Preview Modal Navigation
- Logic Changes: Fixed `Received.tsx` to navigate to `/chat?target=h8&action=previewAcceptEvent` instead of `acceptEvent` directly, correctly triggering the edit modal from the received page.
## Iteration - Add Preview Modal for Event Acceptance
- Logic Changes: Added a preview modal in `Chat.tsx` triggered by `action=previewAcceptEvent`, allowing users to preview and edit the AI-generated acceptance message before sending.
- Logic Changes: Updated `Received.tsx` and `Chat.tsx` to navigate to the preview state instead of immediately accepting the event.
- Routing Changes: Updated `prototype-route.json` to include the new preview states for event acceptance.
## Iteration - Fix Auto Reply Bug
- Logic Changes: Updated `Chat.tsx` to handle the `acceptEvent` action without a specific message payload by dynamically pushing a persona-based auto-reply into the `messages` array.
- Logic Changes: Added an auto-scroll effect (`scrollIntoView`) in `Chat.tsx` triggered by `messages.length` changes, ensuring new messages (including auto-replies) are always immediately visible.
- Bug Fixes: Fixed the bug where the auto-reply message was promised but not rendered upon accepting Nastia's event invitation.