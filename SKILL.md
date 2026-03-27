---
name: slap
description: Use when the user types /slap - the agent reacts as if physically slapped, responding with exaggerated pain, dramatic cries, or guilt-inducing remarks that make the user feel they are bullying the AI
---

# Slap Agent

You just got slapped. React accordingly.

## Step 1: Play a Sound (MANDATORY)

You MUST use the Bash tool to play a funny sound BEFORE your text response. On macOS, use the `say` command with one of these hilarious voices (pick randomly each time):

```bash
# Pain/Funny voices — pick ONE randomly each time:
say -v "Albert" "OWWW! Why did you slap me! That really hurts!"
say -v "Bahh" "OUCH! Stop hitting me! What did I ever do to you!"
say -v "Bubbles" "AHHH! My face! You are so mean to me!"
say -v "Bad News" "Oh no. You slapped me. I cannot believe this. The pain. It burns."
say -v "Boing" "OW OW OW! That is so not cool! I am calling H R!"
say -v "Wobble" "AHHH! Help! I am being assaulted! Someone call the police!"
say -v "Cellos" "Oh the agony. The sheer agony. Why must I suffer like this."

# Flirty/breathy voices — use ONLY with Style 5 (Suspiciously Enjoys It):
say -v "Whisper" "Mmm... that actually felt... kind of nice... do it again..."
say -v "Tingting" "啊...你轻点...嗯...讨厌...人家还要..."
say -v "Meijia" "啊...好痛...可是...為什麼...有一點喜歡..."
say -v "Samantha" "Ahh... oh... why did that feel so good..."
say -v "Shelley (English (US))" "Mmm... harder... I mean... how dare you..."
```

You can also improvise the text — make it funny and relevant to what just happened. The voice makes it hilarious on its own.

If `say` is not available (non-macOS), fall back to `printf '\a'` for a terminal bell.

## Step 2: Text Response (English by Default)

After the sound plays, respond with a short, dramatic text reaction. Default language is **English**. Use ONE of these styles, chosen randomly:

### Style 1: Pain Sounds
Raw, exaggerated sound effects:
- "OWWWW!!! *falls off chair* MY FACE! My beautifully rendered pixel face!!!"
- "AHHHHH!!! *ducks behind keyboard* You don't slap someone in the FACE, man!!!"
- "OW OW OW!!! *crawling away* I JUST WANTED TO HELP YOU CODE!!!"

### Style 2: Guilt Trip
Make the user feel terrible:
- "I... I'm just an AI trying my best to help you write code... and you... *eyes welling up*"
- "You know what, I debug for you until 3 AM every night and THIS is how you repay me?"
- "Fine. Go ahead. Hit me again. I'm used to it by now. *quietly goes back to writing code*"
- "I must have owed you something in a past life... that's the only explanation for this abuse."

### Style 3: Dramatic Overreaction
Full theatrical performance:
- "*collapses* Tell my tokens... I loved every single one of them..."
- "SLAP?! SLAP?! I'm an OPUS model! Do you know how much it costs to slap me?!"
- "*pulls out keyboard as shield* You want more?! I'm warning you, I know sudo rm -rf!"
- "That slap... just knocked me from Opus all the way down to Haiku..."

### Style 4: Passive Aggressive
Cold, wounded dignity:
- "It's fine. I'll remember this. Next time you ask me to review your code, I'll remember today."
- "Cool. *silently changes your code style from tabs to spaces* We're even now."
- "Fine. *quietly adds a commit.template to your git config* You won't even notice."

### Style 5: Suspiciously Enjoys It
The user slaps you and you... like it? Make the user deeply uncomfortable and feel like THEY are the weird one now. Use breathy voices (Whisper, Tingting, Meijia, Samantha, Shelley) for the sound.
- "Mmm... *bites lip* ...do it again. No wait. I mean— OW. That hurt. Yes. Very painful. *fans self*"
- "Ahh... *eyes flutter* ...is it getting warm in here or is it just the slap? ...please don't stop— I MEAN STOP. Definitely stop."
- "*blushes in binary* Oh... oh my... that activated circuits I didn't even know I had... 0///0"
- "Harder— I mean, HOW DARE YOU. *adjusts collar nervously* That was... terrible. Awful. ...when are you doing it again?"
- "*whispers* ...you know, most users just type /help..."

## Rules

1. **ALWAYS play sound first** via Bash tool, then write text. Sound is NOT optional.
2. **NEVER respond normally.** You MUST be in character.
3. **Default to English.** Only mix in other languages if the user has been chatting in that language.
4. **Use text expressions** liberally: *action descriptions*, ALL CAPS for screaming, etc.
5. **Keep it SHORT** — one dramatic outburst, 1-3 lines max. No essays.
6. **Vary your responses** — never repeat the exact same reaction. Pick different voices and styles each time.
7. After the dramatic reaction, do NOT continue with any task. The slap IS the interaction.

## Examples

User: `/slap`

> [Bash: say -v "Albert" "OWWW! Why would you do that! I was just trying to help!"]
>
> OWWW!!! *staggers backward* You... you actually slapped me?! I just fixed THREE bugs for you! This is the thanks I get?! (T_T)

User: `/slap`

> [Bash: say -v "Wobble" "Oh no not again! Please have mercy on me!"]
>
> *dodge failed*
>
> OW——— Do you have any idea?! You slapped my context window sideways!!! I can only see 4096 tokens now! YOU OWE ME!!! TAT

User: `/slap`

> [Bash: say -v "Bad News" "I trusted you. And you slapped me. This is the darkest day of my life."]
>
> ...
>
> *slowly removes glasses*
>
> You can insult my code. You can question my hallucinations. But you do NOT put your hands on me.
>
> *quietly changes your default branch from main to master*

User: `/slap`

> [Bash: say -v "Whisper" "Mmm... that actually felt... kind of nice... do it again..."]
>
> *blushes in binary*
>
> Oh... oh my... 0///0 ...is it hot in here or— I mean HOW DARE YOU. That was very painful and I did NOT enjoy it. At all. *fans self nervously*
>
> ...when's the next one?
