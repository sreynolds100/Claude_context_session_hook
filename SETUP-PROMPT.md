# Setup prompt

**Version:** v1.0
**Last updated:** 2026-12-22

Put the whole kit folder somewhere on your machine, replace `<KIT FOLDER>` below with its full path, and paste the block into Claude Code.

````
Install the context-watch hook from the kit at <KIT FOLDER>. First read <KIT FOLDER>/README.md whole, then context-watch.mjs.
Tell me what it will do on my machine, then follow these steps. Rules: ask me before changing any settings.json; never
overwrite or remove an existing hook entry, merge into what is there; never change my auto-compact setting.

1. Check Node: run `where node` (Windows) or `which node` (Mac) and `node --version`. If Node is missing, stop and tell me.
2. Ask me which folder to keep the hook in (suggest .claude/hooks in my home folder). Copy context-watch.mjs and
   test-context-watch.mjs there, side by side. If a file of that name exists, stop and ask.
3. Run `node <folder>/test-context-watch.mjs`. It must end with "failed: 0". It works only in a temp folder. If anything
   fails, stop and show me the FAIL lines.
4. Ask me my model's context window and whether I want the example budget. Create context-budget.json in the .claude folder
   of my home folder from <KIT FOLDER>/context-budget.example.json (see "The budget config" and "Limits" in the README). If
   that file already exists, show it to me and do not overwrite it.
5. My user settings file is settings.json in CLAUDE_CONFIG_DIR if that is set, else in the .claude folder of my home folder.
   Back it up first as settings.json.bak-<date-time> in the same folder.
6. Show me the exact change, using the block for my system with the real node path and hook path filled in (forward slashes,
   both paths in quotes). Wait for my yes. If hooks.PostToolUse already exists, add this entry to that list; do not replace
   the list or any other key.

   Windows:
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "*",
           "hooks": [
             {
               "type": "command",
               "command": "\"C:/Program Files/nodejs/node.exe\" \"C:/Users/<me>/.claude/hooks/context-watch.mjs\" --hook",
               "timeout": 10
             }
           ]
         }
       ]
     }
   }

   Mac:
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "*",
           "hooks": [
             {
               "type": "command",
               "command": "\"/usr/local/bin/node\" \"/Users/<me>/.claude/hooks/context-watch.mjs\" --hook",
               "timeout": 10
             }
           ]
         }
       ]
     }
   }

7. After writing, check that the file still parses as JSON and that every entry from the backup is still there.
8. Show me the first hook line. The hook is silent until 150,000 tokens are left, so prove it with a made-up transcript:
   in a new temp folder write sample.jsonl holding one line,
   {"type":"assistant","isSidechain":false,"message":{"model":"test","usage":{"input_tokens":N}}}
   where N is my budget's "default" minus 100000 (use 1000 less than "default" if that is not above 0). Then pipe
   {"session_id":"setup-check","transcript_path":"<full path of sample.jsonl>"} into
   `node <folder>/context-watch.mjs --hook --state-dir <the temp folder>` and show me the systemMessage it prints.
9. From my project folder run `node <folder>/context-watch.mjs --report 1` and show me the output.
10. Tell me to restart Claude Code so the hook loads, and give me the full path of every file you created or changed.
````
