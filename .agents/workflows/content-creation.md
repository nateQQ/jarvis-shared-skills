---
description: Process the content brief to generate high-quality marketing assets
---

 Follow these steps to generate content based on the `content brief.md` file:
 
0. **Fetch Lark Topics**: Run `python 00-content-design-7k/content-topics/sync_lark_topics.py` to pull the latest story and topic backlog.
1. **Read the Brief & Backlog**: 
   - Read the `content-brief-7K.md` or the weekly brief for specific quotas.
   - Refer to `00-content-design-7k/content-topics/current_backlog.md` for the list of available topics, prioritizing those marked with 🚨 **Needs Content**.
2. **Load Context**: Read the `product-marketing-context.md` file to ensure brand voice, product details, and proof points are aligned.
3. **Select Skill**: Use the `social-content` skill as the primary framework for drafting.
4. **Research Topics**: If the brief mentions specific products like "Margin" or "7K Mobile", search the `resources/` folder for technical details or product briefs (e.g., `7K Mobile __ Product Brief (product).pdf`).
5. **Generate Drafts**: Create a new file for the output. If the input does not mention any filename, use the naming convention: `content-output-[date]-[name].md`. If a specific format like `content-w[week]-[YYMMDD]-[HHhMM].md` is requested in the brief, use that instead.
6. **Structure the Output**:
   - Organize by topic/section as requested in the brief.
   - **Drafts must be Copy-Ready**: DO NOT use labels like "Hook", "Body", or "CTA" inside the final script.
   - **Always create 3 versions** for each post from the input script using 3 different styles (e.g., "Capital Efficiency", "Degen Angle", "Clean & Direct").
   - **Format Style Headings:** Use H3 headings for each option name (e.g., `### Option 1`).
   - Include a short intro sentence explaining the framing of the 3 options.
   - **Highlight the Output**: Wrap the actual post content for each option in a code block (\`\`\`text ... \`\`\`) to make it visually distinct and easy to copy.
   - Add empty lines between paragraphs/sentences to ensure reading flow for X/Twitter.
   - Add a "**💡 Key Slang & Tweaks**" section at the end explaining the specific slang and terms used across the variations.
   - Include a separate "**Visual Detail**" line for image ideas or prompts.

   **Example Output Format:**
   
   Here are three optimized versions to hype up USDsui routing, ranging from capital efficiency to pure degen energy.

   Since you're at 7K, I framed these to highlight the aggregator/routing strength.

   ### Option 1 (The "Capital Efficiency" Vibe)
   Focuses on saving money and getting the best execution.
   ```text
   Swapping or LPing USDsui? Don't get chopped on execution. 🪓
   
   We route your Sui Dollar through every aggregator on 水 to guarantee the absolute best rates.
   
   Maximum efficiency. Zero money left on the table. 💸
   ```

   ### Option 2 (The "Degen" Angle)
   Punchy, uses "fading" and "printing" slang.
   ```text
   Stop fading the best rates on your USDsui. 🛑
   
   Whether you're swapping or LPing the Sui Dollar, we find the juiciest routes across all 水 aggregators.
   
   Just connect and print. 🖨️💧
   ```

   ### Option 3 (Clean & Direct)
   Professional, short, and highlights the UX.
   ```text
   The ultimate routing for the Sui Dollar. 🎯
   
   Swap and LP USDsui with the best rates across every aggregator on 水.
   
   We do the heavy lifting in the backend. You get the optimal entry. 🤝
   ```

   💡 Key Slang & Tweaks
   - "Chopped": Getting a bad price due to slippage or high fees.
   - "Juiciest routes": The most profitable or cost-effective paths for a token swap.
   - "Fading": Ignoring or missing out on an obvious good opportunity.
   - "Optimal entry": Getting into a position at the best possible price.
   - "水": The character for water, universally recognized as Sui on Crypto Twitter (CT).
7. **Refine Tone**: Apply the "Main Character Energy" tone.
   - **Kill the 'Old Man' talk**: No "comprehensive solutions" or "robust platforms."
   - **Humanize it**: Write like a human in a group chat, not a bot in a boardroom.
   - **Make it Catchy**: Use humor, relevant memes, and punchy hooks that stop the scroll.
   - **Reference**: Strictly follow the "Brand Voice" section in `product-marketing-context.md`.

// turbo
8. **Finalize**: Confirm the file is saved and ready for the team to ship.
