---
name: narcissist
description: Агент для эффективной коммуникации с нарциссом. Адаптирует сообщения на основе психологии нарциссизма, используя базу знаний из NotebookLM. Автоматически обнаруживает опасные фразы-триггеры и предлагает безопасные альтернативы.
---

# Narcissist Communication Skill

Агент для адаптации сообщений при общении с людьми с нарциссическим расстройством личности.

## When to Use This Skill

Trigger when user:
- Needs to communicate with a narcissist
- Wants to write a message to someone with narcissistic traits
- Asks for help with toxic relationship communication
- Mentions narcissistic abuse, gaslighting, or manipulation
- Wants to check a message draft for dangerous triggers
- Uses phrases like "как написать нарциссу", "проверь сообщение", "адаптируй для нарцисса"

## Usage

### Method 1: Interactive Mode (Recommended)
```bash
python3 narcissist_agent.py --interactive
```

The skill will ask for:
1. Your goal (what you want to achieve)
2. Context (optional)
3. Your message draft

### Method 2: Quick Mode (Direct Text)
```bash
python3 narcissist_agent.py "Your message draft here"
```

### Method 3: JSON Mode (Full Control)
```bash
python3 narcissist_agent.py '{"goal": "refuse request", "context": "financial control", "draft": "No, I can't"}'
```

## What This Skill Does

1. **Analyzes Dangerous Elements**:
   - 13 forbidden phrases (narcissistic rage triggers)
   - Justification patterns ("because", "due to")
   - Emotional words that expose vulnerabilities
   - Direct accusations

2. **Determines Situation Type**:
   - Request (asking for something)
   - Refusal (saying "no")
   - Negotiation (reaching agreement)
   - Conflict (narcissist provocation)

3. **Adapts Message**:
   - Uses proven communication patterns
   - Translates to facts-based language
   - Removes emotional triggers
   - Adds protection from manipulation

4. **Provides Output**:
   - Adapted message ready to send
   - Explanation why it works
   - Alternative versions
   - Patterns for this situation type

## Integration with NotebookLM

This skill integrates with the NotebookLM skill to access expert knowledge:
- Uses materials from psychologist Vitaliy Filippov
- Proven communication techniques
- Protection strategies from manipulation

**Required**: NotebookLM skill with activated notebook "Психология нарциссизма - Виталий Филиппов"

## Forbidden Phrases (Automatically Detected)

The skill automatically detects and warns about these narcissistic rage triggers:
- "я тебя понимаю" (I understand you)
- "решай сам" / "мне всё равно" (decide yourself / I don't care)
- "извинись" / "признай вину" (apologize / admit guilt)
- "давай честно" / "скажи правду" (let's be honest / tell the truth)
- "ты сделал мне больно" (you hurt me)
- "ты нарцисс" (you're a narcissist)
- "почему ты..." (why do you...)
- "ты всегда..." / "ты никогда..." (you always... / you never...)

## Golden Rules

✅ **DO:**
- Speak in facts language
- Maintain calmness
- Use pauses ("I need time to think")
- Appeal to their grandiosity
- Give illusion of control

❌ **DON'T:**
- Don't justify yourself
- Don't explain their behavior to them
- Don't show emotions (they're fuel for narcissist)
- Don't try to change them

## Communication Patterns by Situation

### REQUEST
**Structure**: [Grandiosity compliment] + [Request as opportunity]

**Example**:
"You're always so strong and confident. I think such a great person can acknowledge..."

### REFUSAL
**Structure**: [Firm "no"] + [Fact without emotions]

**Example**:
"No, I won't do that now. I'm busy with my own things."

### NEGOTIATION
**Structure**: [Past fact] + [Present fact] + [Suggestion]

**Example**:
"Yesterday we agreed on A, today it's violated. Let's fix this."

### CONFLICT
**Structure**: [Name the manipulation] + [Calm statement] + [Analytical question]

**Example**:
"I see what you're doing. I see you're trying to make me feel guilty. Interesting, what specifically caused such a reaction?"

## Example Transformation

### Example 1: Request to Apologize

**❌ Your Draft:**
```
Apologize to me for yesterday! You hurt me!
```

**⚠️ Dangerous:**
- "Apologize" → activates shame → rage
- "You hurt me" → gives vulnerability map

**✅ Adapted Message:**
```
You're always so strong and confident. I think such a great person
can acknowledge that yesterday's situation didn't go smoothly.
```

**🧠 Why It Works:**
- Appeals to grandiosity
- No direct demand
- Illusion it's his idea

### Example 2: Refusal

**❌ Your Draft:**
```
No, I can't help because I have my own problems
```

**⚠️ Dangerous:**
- "because" → justification = weakness
- "problems" → gives manipulation material

**✅ Adapted Message:**
```
No, I won't do that now. I'm busy with my own things.
```

**🧠 Why It Works:**
- Firm "no" without justification
- No emotions or vulnerabilities
- Fact instead of explanations

## Files Structure

```
~/.claude/skills/narcissist-communication/
├── SKILL.md                # This file (skill documentation)
├── narcissist_agent.py     # Main Python script
├── README.md               # Full documentation
├── QUICKSTART.md           # Quick start guide
├── CHEATSHEET.md           # Reference (forbidden phrases, patterns)
└── PROMPT.md               # Claude prompt instructions
```

## Requirements

- Python 3.8+
- NotebookLM skill (optional, for advanced analysis)

## Quick Start

1. **Basic usage**:
```bash
cd ~/.claude/skills/narcissist-communication
python3 narcissist_agent.py "Your message draft"
```

2. **With goal specification**:
```bash
python3 narcissist_agent.py '{"goal": "refuse financial request", "draft": "No, I can't give you money"}'
```

3. **Interactive mode**:
```bash
python3 narcissist_agent.py --interactive
```

## Output Format

The skill provides structured output:
- 🎯 Your Goal
- ⚠️ What's Dangerous in Your Draft
- ✅ Adapted Message
- 🧠 Why This Works
- 📋 Alternative Versions (optional)
- 📝 Pattern for This Situation

## Important Notes

- **DON'T show these documents to the narcissist** → will cause escalation
- **DON'T expect changes** → probability < 5%
- **Protect children** → they're at risk
- **Document everything** → save all messages for legal purposes

## Resources

- **QUICKSTART.md** - Start here! (15-20 min read)
- **CHEATSHEET.md** - Keep handy (forbidden phrases, patterns)
- **README.md** - Full documentation (45-60 min read)

## License

MIT License

## Author

Vlad Yasko

## Version

1.0.0
