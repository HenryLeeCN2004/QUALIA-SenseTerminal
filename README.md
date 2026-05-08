# QUALIA-SenseTerminal
A sensory design web terminal that translates environmental data and audio input into AI-generated poetry.

### ⚠️ Important Setup: API Key Required

To enable the core AI functionality (generating dynamic poetry based on your environment and audio context), you must provide your own Qwen Vision AI API Key. 

**How to set it up:**
1. Open the HTML file in any code/text editor.
2. Locate line 729.
3. Replace the placeholder string with your actual API key like this:
   `const QWEN_API_KEY = "Your_Actual_API_Key_Here";`

*Note: If no valid API key is provided, the terminal will run in "fallback mode" and will only display pre-set, static default poems instead of dynamically generated ones.*
