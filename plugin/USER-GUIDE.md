# GeodeQuill user guide

GeodeQuill helps an AI write the way you do. You give it a few things you wrote, and it learns your voice. After that, ask it to write or rewrite anything in that voice, in whatever tone you need.

## 1. Install it

Get the files from geodeforge.com/geodequill/. Then pick the line for the AI you use.

- **Claude on the web or in the desktop app** (every plan, including Free): select **Plugins** in the sidebar. Select **Add**, then **Upload plugin**, and choose the file that starts with `geodequill-skill`. If your sidebar still says **Customize**, go there instead, then to **Skills**; select **+**, then **Create skill**, then **Upload a skill**. Code execution has to be turned on in Claude's settings.
- **Claude desktop app**, the other way in: install the file that ends in `.plugin`.
- **Claude Code:** type `/plugin marketplace add GeodeForge/geodequill`, then `/plugin install geodequill@geodeforge`.
- **ChatGPT:** in the sidebar, select **Plugins**, then the **Skills** tab. Select **Add**, then **Upload from your computer**, and choose the file that starts with `geodequill-skill`. ChatGPT checks the file before it turns on. Not every ChatGPT plan has skills yet. One OpenAI help page names the business plans; another says every paid plan except Free and Go. If you don't see the Skills tab, or ChatGPT says skills aren't available for your account, your plan doesn't have them.
- **Codex, GitHub Copilot, Gemini CLI, Cursor and other tools that use skills:** unzip the file that starts with `geodequill-skill` into the tool's skills folder. Your tool's help pages say where that folder is.
- **Tools that use MCP connectors** (such as Claude Desktop, Cursor, VS Code): see the README that comes with the file that starts with `geodequill-mcp`.

**Updating GeodeQuill.** In Claude, open the **Plugins** page, right-click GeodeQuill, choose to update it, and drop in the new file or pick it. There is no need to remove the old one first. Your voices and tones stay: they aren't kept inside GeodeQuill. (If you packed your voices with version 0.6.6 or 0.6.7, see the end of section 6 first.) In other apps, add the new file the way you added the first one; if the app says a skill with that name already exists, delete the old one, then add the new one. In Claude Code, run `claude plugin marketplace update geodeforge` and then `claude plugin update geodequill@geodeforge` in a terminal, then restart Claude Code. In tools with a skills folder, replace the old skill folder with the new one. To check which version is answering, ask **"Which version of GeodeQuill are you using?"** If your app also lists `geodequill-voices`, leave it: that one is your voices.

**Hearing about new versions.** GeodeQuill can't check for updates itself, because it makes no connection of its own. To get an email when a new version comes out, sign in to GitHub, open github.com/GeodeForge/geodequill, select **Watch**, then **Custom**, tick **Releases**, and select **Apply**. In Claude Code, updates can arrive on their own: type `/plugin`, open **Marketplaces**, pick **geodeforge**, and choose **Enable auto-update**.

## 2. On a phone or tablet

- **ChatGPT:** add GeodeQuill on chatgpt.com, if your plan has skills. Whether the ChatGPT phone and desktop apps then use it isn't confirmed yet.
- **Claude:** the phone app can't add GeodeQuill. Add it once from a computer, on the Claude website or in the desktop app, and the phone app uses it from then on.
- Your voices come with you. Section 6 explains how.

## 3. Teach it your voice

Say: **"Set up my voice."**

It asks for three or more things you wrote yourself: emails, posts, letters, anything. About a page in total is enough. If you also have transcripts of yourself talking, add those. They teach it how you sound out loud, for speeches and casual replies.

It also asks how you'd like to come across, such as blunt or gentle, or formal or casual. Every answer is optional. Your samples matter most.

At the end it writes a short test paragraph and asks whether it sounds like you. Tell it what's off.

## 4. Write in your voice

- **"Write this in my voice:"** followed by your notes.
- **"Make this sound like me:"** followed by text you want rewritten. It keeps every fact and changes only the wording.
- **"Stay in my voice."** Everything it writes for the rest of the chat uses your voice.
- **"Light edit"**, **"just polish"** or **"keep my wording":** followed by your text. It fixes typos, grammar and machine-sounding phrases and leaves your sentences as you wrote them. No voice is needed for this.

**Words it must never change.** Tell it which words to keep exactly, such as product names or a set phrase: **"keep 'Net 30' exactly"**. Every rewrite keeps them as you wrote them. It offers to save them so you don't have to repeat them; to see the saved list, ask **"what are my protected words?"** If you ask for a check, the checker tells you if one went missing.

**Teach it from your edits.** When you change a draft to how you'd really say it, paste your version back and say **"here's how I changed it, learn from that."** Your voice is measured again with your edit added, and it tells you what moved. Only your own words count: if your version is still mostly its draft, it says so and changes nothing. A short edit may not be enough on its own; it can gather a few and learn them together.

If a real example or number would make the piece better, it asks you for one instead of making it up.

AI apps sometimes answer a short request themselves without opening GeodeQuill. Anthropic's own guide for people who write skills says Claude tends to skip a skill on a short, simple request, even when the request matches the skill's description exactly (the skill-creator guide at github.com/anthropics/skills). To make sure it's used, start with **"Use GeodeQuill to…"**, for example **"Use GeodeQuill to write a thank-you note like Jane Austen."**

**The note at the end.** After each piece, GeodeQuill adds a short note: blanks you need to fill in, "in the style of" when the voice is a real person, and an offer to run its checker. The note is not part of your text: copy the text, not the note.

**How drafts are checked.** GeodeQuill reviews every draft by reading it against its list of machine-writing habits and your voice's habits. Then its note offers to run the checker, which measures the draft exactly against your voice. Say yes and you will see your app run code (it may ask your permission first); if nothing runs, the check did not happen. Some apps can't run code; GeodeQuill then says it can't measure there, goes through the text again by hand against the checker's lists, and tells you what it changed, with no numbers. If you don't want the offer, tell it to stop asking.

**"Allow code?"** Your app may ask permission to run code. That is GeodeQuill's checker. It only asks after you say yes to a check. Allowing it lets the checker run; saying no is fine, and the draft was still reviewed by reading.

**Checking a draft yourself.** Paste any draft at geodeforge.com/geodequill/check/. The same checker runs there, inside your browser, and what you paste stays on your device.

## 5. Pick a voice or a tone

- **"List my voices"** shows your saved voices, then the built-in ones, as a numbered list. Answer with a number or a name.
- **"List tones"** shows the tones: professional, formal, casual, friendly, modest, confident, intimate, playful, direct, diplomatic, empathetic, persuasive and plain.
- Or just name one: **"in a formal tone"**, **"make it slightly warmer"**, **"very casual"**.
- **"Make it easier to read"**, **"simpler"** or **"less jargon"** uses the plain tone: everyday words and shorter sentences, with every fact kept. If you ask for a check, GeodeQuill tells you the reading level before and after: very easy, easy, standard, hard or very hard.

A tone changes how your voice speaks, not who is speaking. You can describe a tone of your own and ask GeodeQuill to save it.

You can keep several voices: a work voice, a casual voice, a character. GeodeQuill also comes with ten built-in voices of famous writers whose work is free of copyright: Mark Twain, Jane Austen, Charles Dickens, Abraham Lincoln, Oscar Wilde, Frederick Douglass, Louisa May Alcott and Will Rogers in English, Lu Xun in Chinese and José Martí in Spanish. Say **"write this like Jane Austen"**, or pick one from the list. You can build others the same way. Writing in a real person's voice is always labelled "in the style of" them.

## 6. Where your voices are kept

On your computer, in a folder named `.geodequill` inside your home folder. Every AI app on that computer that has GeodeQuill installed can use the same voices. Your protected words are kept there too.

A voice is one small file, so you can hand it to a teammate and their GeodeQuill writes in it too. Send them the voice file; they add it to their own `.geodequill/voices` folder, or attach it in a chat.

**GeodeQuill works best with memory turned on.** In Claude, it's the **Generate memory from chats** setting, in Settings. Chats on the web and on your phone lose their files when they end. Memory lasts, and it follows your account. With it on, you set a voice up once and it's on the website, in the desktop app and on your phone. It changes when you teach it something new, and updating GeodeQuill leaves it alone. You have no file to look after. GeodeQuill tells you before it saves the first one; say so if you'd rather it didn't. To take a voice out, say "Forget my voice" and its name.

What goes into memory is the voice itself: your habits, favourite words, measurements, and what you said about your style. The list of samples you gave, and anything the AI only guessed about you, stay out.

**If you keep memory off, or your app has none,** your voices travel in a small add-on called `geodequill-voices` that sits beside GeodeQuill. In Claude, the first time:

- Set up your voice, or say "Pack my voice" if you already have one. GeodeQuill gives you a file whose name starts with `geodequill-voices`. Download it.
- Open **Plugins**, select **Add**, then **Upload plugin**, and choose the file. Don't double-click it: that only attaches it to a chat.
- Check that your plugins list shows both `geodequill` and `geodequill-voices`. Keep both. Then say "List my voices" in a new chat: yours come first.

When a voice changes, GeodeQuill gives you a new file. If it doesn't, say "Pack my voice". Open **Plugins**, right-click `geodequill-voices`, choose to update it, and pick the new file. Until you do, your other devices keep the old voice. Updating GeodeQuill itself never touches this add-on. In other apps, add the file the way you added GeodeQuill, and put each new one in place of the old one.

If you turn memory on later, say "Remember my voice" and GeodeQuill moves your voices there. Anyone you give a `geodequill-voices` file to gets your voices.

**If you packed your voices with version 0.6.6 or 0.6.7,** they went inside GeodeQuill itself, and updating removes them. Attach that packed file in a chat after updating and say "Pack my voice". GeodeQuill takes the voices back out and keeps them the new way.

## 7. What it won't do

- It won't promise to get past AI detectors. They guess, and they're often wrong.
- It's built not to invent memories, quotes, numbers or opinions and put them in your mouth. Read the draft before you send it: no check catches every invented detail.
- It won't use tricks like invisible characters or deliberate typos.
- It won't check every language the same way. It writes in any language; if you don't say which, it writes in the language you asked in. It looks for machine-writing phrases in English, Chinese (simplified and traditional), Spanish, Japanese, Korean, Turkish, German, Russian and Finnish. In every language it checks punctuation, layout and paragraph rhythm, and sentence rhythm wherever the writing marks where sentences end (Thai, Lao and Tibetan don't). For a language with no phrase list, its report says when the phrase check didn't run. Reading level is measured only for writing in the Latin alphabet, such as English or Spanish.

## 8. If something seems off

- **It doesn't sound like you:** give it more samples, especially casual ones, and say "update my voice". Or edit one of its drafts the way you'd write it, paste your version back, and say "learn from that".
- **It asks to set up a voice when you already have one:** in ChatGPT, attach your saved voice file first. Elsewhere, say "list my voices" to check it's there.
- **It doesn't seem to be using GeodeQuill** (no voice, no "in the style of" label, no note at the end): start the request with "Use GeodeQuill to…".

## 9. Tell us what's wrong

Found a fault, or a claim that doesn't hold up? Email **quill@geodeforge.com**. An example helps a lot, but leave it out if it's private. A person reads every message.

GeodeQuill is free and open source under the MIT licence. The code is at github.com/GeodeForge/geodequill.
