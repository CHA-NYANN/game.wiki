# Campaign Level Details

## Table of Contents

- [Campaign Level Details](#campaign-level-details)
  - [Campaign Structure](#campaign-structure)
  - [Tutorial Campaign](#tutorial-campaign)
    - [Tutorial 1-1 (Training Area)](#tutorial-1-1-training-area)
    - [Tutorial 1-2 (Real Combat Basics)](#tutorial-1-2-real-combat-basics)
    - [Tutorial 1-3 (Tactical Thinking)](#tutorial-1-3-tactical-thinking)
    - [Tutorial 1-4 (Player Mode Introduction)](#tutorial-1-4-player-mode-introduction)
  - [Campaign I — Get Start With Solo Player](#campaign-i--get-start-with-solo-player)
    - [Campaign 1-1 (First Real Battle)](#campaign-1-1-first-real-battle)
    - [Campaign 1-2 (The Real Challenge Begins)](#campaign-1-2-the-real-challenge-begins)
    - [Campaign 1-3 (Adaptive AI)](#campaign-1-3-adaptive-ai)
    - [Campaign 1-4 (Survival Challenge)](#campaign-1-4-survival-challenge)
    - [Campaign 1-5 (The Final Test)](#campaign-1-5-the-final-test)
  - [Campaign II — Turn Modes](#campaign-ii--turn-modes)
    - [Campaign 2-1 (Fast Reflex Test)](#campaign-2-1-fast-reflex-test)
    - [Campaign 2-2 (Tactical Mindset)](#campaign-2-2-tactical-mindset)
    - [Campaign 2-3 (Extended Battle)](#campaign-2-3-extended-battle)
    - [Campaign 2-4 (Think Before You Act)](#campaign-2-4-think-before-you-act)
    - [Campaign 2-5 (Ultimate Strategic Battle)](#campaign-2-5-ultimate-strategic-battle)
  - [Campaign 3 — Control Modes](#campaign-3--control-modes)
    - [Campaign 3-1 (Master of Control)](#campaign-3-1-master-of-control)
    - [Campaign 3-2 (Command & Conquer)](#campaign-3-2-command--conquer)
    - [Campaign 3-3 (Control Evolution)](#campaign-3-3-control-evolution)
    - [Campaign 3-4 (From Hands to Code)](#campaign-3-4-from-hands-to-code)
    - [Campaign 3-5 (Beyond Manual Control)](#campaign-3-5-beyond-manual-control)
  - [Campaign 4 — Player Modes](#campaign-4--player-modes)
    - [Campaign 4-1 (Multiplayer Mayhem)](#campaign-4-1-multiplayer-mayhem)
    - [Campaign 4-2 (Online Challenger)](#campaign-4-2-online-challenger)
    - [Campaign 4-3 (Proving Ground)](#campaign-4-3-proving-ground)
    - [Campaign 4-4 (AI Takeover)](#campaign-4-4-ai-takeover)
    - [Campaign 4-5 (Battle of the Machines)](#campaign-4-5-battle-of-the-machines)
  - [Multiplayer Mode — Ranked Matchmaking & Penalty System](#multiplayer-mode--ranked-matchmaking--penalty-system)
    - [Matchmaking System](#matchmaking-system)
    - [Leaderboard & Ranking System](#leaderboard--ranking-system)
    - [Defeat Penalty System](#defeat-penalty-system)
    - [Exclusive Multiplayer Mode Rewards System](#exclusive-multiplayer-mode-rewards-system)


## Campaign Structure
- One Tutorial Campaign must be completed before access to subsequent campaigns is granted.
- Two Campaign Maps remain initially locked and will become accessible upon the completion of the prior campaign.
- Each Campaign Map comprises three standalone campaign battles.
- Every campaign battle incrementally introduces a distinct gameplay mode.
- Multiplayer functionality becomes available only after the player has successfully completed all campaign stages.
- A "Back" button is available to navigate to the preceding menu.

## Tutorial Campaign

This is mandatory basic training that introduces the core gameplay of Sumobot before the player enters the main campaign. It consists of:

### Tutorial 1-1 (Training Area)

**Objective:**
- Teach the player how to accelerate to move forward.
- Teach the player how to turn to direct the robot toward the objective.
- Teach the player how to dash for fast acceleration.
- Explain the basic rules of the arena, such as:
    - Start countdown before the game begins.
    - Time limit to complete the challenge.
    - Out-of-bounds rule (if the robot leaves the arena, it is considered a loss).

**Required:** Available from the beginning of the game.  
**Unlocks:** Tutorial 1.2 — Real Combat Basics.  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**

- The player will see a short instruction on how to control the robot.
- There are UI button indicators that will highlight main controls (move, turn, and dash).
- A timer will start to set the time limit for completing the challenge.
- There are 3 checkpoint points in the arena highlighted with glowing circles.
- The player must move through all the points before time runs out.
- Each time the player passes a point, visual or audio effects will appear as feedback.

**Control Teaching:**
- **Accelerate (Move Forward)**
    - The player must press the forward button to move toward the first checkpoint.
    - Button W and Button PgUp.
- **Turn (Turning Left/Right)**
    - The player must adjust the direction to reach the next checkpoint.
    - Button A & D and Button PgLeft & Button PgRight.
- **Dash (Sprint)**
    - The player will be asked to use dash to reach the last checkpoint in time.
    - Dash has a short cooldown.
    - Button S and Button PgDn.
- **Special Skill**
    - The player has an advantage in the form of a special skill, such as “Boost” or “Stone,” at the start of the game. The AI will also be able to use it later.
    - Special Skill has a long cooldown, so it must be used carefully.
    - Button Space and Button Ctrl Right.

<img width="857" alt="Image" src="https://github.com/user-attachments/assets/21cf6a45-10b7-4f09-887d-5f6ed79113c4" />

**Arena Basic Rules:**
- The player will be given a 3...2...1 countdown before they can move.
- If the player fails to reach the last checkpoint within a certain time, they must retry.
- If the player goes out of the arena boundaries, they are considered failed and must restart from the last checkpoint.

---

### Tutorial 1-2 (Real Combat Basics)

**Objective:**
- Introduce turning system and how turning angle affects the battle.
- Introduce two main gameplay modes:
    - Fast Mode (Real-Time) → Player directly controls the robot in real time.
    - Strategic Mode (Turn-Based, STB) → Player makes decisions in turns before they are executed.
- Train the player in battle mechanics, especially in pushing the enemy out of the arena.
- Introduce simple AI enemy that can move and provide a light challenge.

**Required:** Complete Tutorial 1.1 — Training Arena.  
**Unlocks:** Tutorial 1.3 — Advanced Control Modes.  
**Player Mode:** PvAI  
**Turn Mode:**
    - Fast (Real-Time Mode)  
    - Strategic (Turn-Based, STB Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**

#### 1. Starting the Tutorial
- The player will see the combat mode selection screen:
    - Fast Mode (Real-Time)
    - Strategic Mode (Turn-Based, STB)
- The player will get a brief instruction about turning mechanism and how it affects the battle.

#### 2. Fast Mode (Real-Time Combat)
- The player must push the AI enemy out of the arena within a limited time.
- The player has full control of their robot in real time.
- The enemy robot (AI) has simple movement patterns:
    - Moves slowly in random directions but tries to avoid the edge of the arena.
    - Occasionally, the AI will bump the player to give a small challenge.
- The player must use proper speed and turning to push the enemy out.
- The player must understand that bad turning can make them fall out of the arena.
- The AI will try to survive as long as possible, so the player must find an effective angle to attack.

**Additional Systems:**
- Knockback Effect → If robots collide, there will be a small knockback effect.
- Arena Boundaries → If one robot goes out of bounds, the match ends.
- AI Position Indicator → A marker on screen helps the player see the AI's position.

#### 3. Strategic Mode (Turn-Based, STB)
- The player must strategize to push the AI enemy out of the arena in a few turns.
- Each turn, the player chooses an action (e.g., move forward, turn, or dash) before execution.
- The AI enemy also chooses its action, then both robots move simultaneously after selection.
- There is a limited time to choose an action before the turn is executed.
- The AI in this mode will have more predictable movement patterns, but will still present a challenge.
- The player must think ahead and consider the possible AI movement.
- Mistakes in choosing turns can trap the player or cause them to be pushed by the AI.
- If the player is not careful, they can exit the arena due to miscalculation.

**Additional Systems:**
- Movement Simulation Before Execution → The player can preview the trajectory line before confirming an action.
- Action Selection Timer → A timer gives time limits for choosing an action each turn.
- Turn Execution Animation → After selection is complete, both robots move together according to the chosen strategy.

**Additional Technology**
- Real-Time Mode requires responsive control and direct collision detection.
- Turn-Based Mode requires simultaneous decision-making systems and movement prediction.
- AI must have predictable but not completely static movement patterns.
- AI in Real-Time Mode can have simple avoidance movements.
- AI in Turn-Based Mode can have probability-based logic, for example:
    - If the player is near the edge of the arena, the AI may choose to bump.
    - If the player is too close, the AI may try to retreat to avoid.
- If the player bumps into the AI or vice versa, there will be a push effect.
- Knockback can differ between Fast Mode and Strategic Mode to match the gameplay.
- Visual indicators to show where the robot will move.
- Path preview lines in Turn-Based Mode to help the player plan strategy.
- Short notifications before each mode starts.

---

### Tutorial 1-3 (Tactical Thinking)

**Objective:**
- Introduce 3 control methods in the game:
  - UI Button (Manual Control) – Standard method, press buttons to act.
  - Live Command (STB Mode) – Type commands to control the robot.
  - AI Scripting – Write scripts to control the robot automatically.
- Train the player to think strategically and choose the most appropriate control method.
- Introduce AI programming basics for players seeking advanced challenges.

**Required:** Complete Tutorial 1.2 — Real Combat Basic  
**Unlocks:** Tutorial 1.4 — Player Mode Introduction  
**Player Mode:** PvAI  
**Turn Mode:**
- Fast (Real-Time Mode)  
- Strategic (Turn-Based, STB Mode) 

**Control Mode:**
- UI Button (User Interface Controls)  
- Live Command (STB Mode)  
- AI Script (Basic AI Programming)

**Descriptions:**
This tutorial is divided into 3 parts, each explaining a different control method.

1. **Manual Controls (UI Buttons)**
   - Ensure the player can control the robot with standard buttons before trying more complex methods.
   - The player uses UI buttons to accelerate, turn, and dash.
   - AI enemy will move passively and give the player time to understand the controls.
   - The player must complete the challenge of pushing the enemy out of the arena within 60 seconds using only UI buttons.
   - The player must master accurate turning to avoid falling out of the arena.
   - Dash cooldown is introduced to prevent excessive use.

2. **Live Command Mode (STB)**
   - Introduce controlling the robot using typed commands.
   - The player can only type commands to control the robot in Turn-Based Mode (STB).
   - Example commands:
     - "MOVE FORWARD" → Robot moves forward.
     - "TURN LEFT" → Robot turns left.
     - "TURN RIGHT" → Robot turns right.
     - "DASH NOW" → Robot dashes forward.
   - The player must input commands within a time limit before turn execution.
   - Commands must be typed quickly and accurately. Mistakes or delays can be exploited by the AI enemy.
   - The player must understand that "TURN LEFT" without "MOVE FORWARD" will not move the robot.

**Additional Systems:**
- Timer to select commands (e.g., 5 seconds before execution).
- Text indicator above the robot showing the last executed command.
- May be developed into real-time mode with cooldown, allowing command typing at any time but with delays before the next command.

3. **Basic AI Scripting Mode**
   - Introduce basic programming for robot control so the player can create their own AI.
   - The player is given a basic AI script template controlling robot movement.
   - The script can be edited to customize robot behavior.
   - The player can modify parameters such as:
     - When the robot should attack.
     - How the robot reacts when approached by an enemy.
     - How fast the robot moves based on arena position.
   - After scripting, the robot will fight automatically based on the player's code.
   - The AI enemy also uses a simple script, so the player must optimize their strategy to win.
   - Poor scripting can lead to robot errors (e.g., endlessly moving forward without considering arena boundaries).
   - The player must observe the match and refine their code if the initial strategy fails.

**Additional Systems:**
- Simple debugger that reports code errors to the player.
- AI movement simulation before the match starts, allowing players to test scripts.
- "Edit & Retry" button lets players revise scripts before restarting the battle.

**Additional Technologies:**
- Live commands must have cooldown in real-time mode.
- In real-time, commands cannot be typed continuously without delay.
- Each command's cooldown must be tested for proper timing.
- Editable template code for players.
- AI enemies must be simple enough for beginners but still follow beatable patterns.
- AI difficulty can increase if the player selects advanced mode after completing the tutorial.

---

### Tutorial 1-4 (Player Mode Introduction)

**Objective:**
- Introduce the three primary game modes in Sumobot:
  - **PvP (Player vs Player, Local Only)** — Players can directly compete against their friends on the same device.
  - **PvAI (Player vs AI)** — Players face off against AI opponents with pre-determined movement patterns.
  - **AIvAI (AI vs AI)** — Players do not control the robots directly, but rely entirely on AI scripts.
- Explain how each mode operates and highlight the strategic differences across modes.
- Help players understand when to apply manual or automated strategies during battles.

**Requirement:** Complete Tutorial 1.3 — Tactical Thinking  
**Unlocks:** Campaign Map 1 — Get Started With Solo Player

**Player Modes:**
- **PvP:** Local multiplayer duels on a single device.
- **PvAI:** Player-controlled robots face automated AI opponents.
- **AIvAI:** AI scripts created by the player engage in combat with other AI.

**Turn Modes:**
- **Fast Mode:** Real-Time combat.
- **Strategic Mode (STB):** Turn-Based strategy combat.

**Control Modes:**
- **UI Button:** User Interface-based controls.
- **Live Command:** Direct command inputs (available in STB Mode).
- **AI Script:** Simplified AI programming.

**Descriptions:**

**1. PvP Mode (Player vs Player, Local)**
- Enables two players to compete using a single device.
- Player 1 and Player 2 use separate controls to operate their respective robots.
- This mode is available only as local multiplayer; online PvP remains under development.
- Players may choose between Fast Mode or Strategic Mode before starting the match.
- Dual Control Options:
   - On PC: Player 1 uses WASD keys; Player 2 uses Arrow Keys.
   - On Mobile: Two sets of UI buttons are available, one on each side of the screen.

**2. PvAI Mode (Player vs AI)**
- Tests players in battles against AI with specific movement patterns.
- AI behavior is more complex than in earlier tutorials.
- AI may use defensive or offensive strategies depending on its programmed pattern.
- In some cases, AI may attempt to escape, requiring players to develop chase tactics.
- AI can operate at different difficulty levels:
  - **Easy AI:** Moves randomly without any strategy.
  - **Medium AI:** Avoids collisions and occasionally attacks.
  - **Hard AI:** Uses complex tactics, such as waiting for player vulnerability before striking.
- AI features a follow-path mechanism that allows them to move in specific patterns to avoid the player.

**Additional Systems:**
- Requires an AI Pathfinding System where AI can follow adjustable movement routes (e.g., staying near the center of the arena).
- May use waypoints or navmeshes to assist AI in finding optimal paths.

**3. AIvAI Mode (AI vs AI)**
- Players can create their own AI scripts and watch the battle between two AIs.
- Players do not control the robots directly but rely on the code they have written.
- The player's AI will fight against an enemy AI using the predefined logic.
- Similar to Tutorial 1.3 — AI Scripting, but this time involves two opposing AIs.
- Players must write better scripts than the enemy AI to win. If the script is not optimal, the AI may make mistakes or lose quickly.

**Additional Systems:**
- A simplified Debugging & Preview Toolset is required so that if there are errors in the code, the game will notify and explain the issue.
- During matches, indicators will show the latest command executed by each AI.
---

## Campaign I — Get Start With Solo Player

Upon completion of the tutorial segment, the player advances to Campaign I, which is designed to provide an immersive solo combat experience against AI-controlled opponents. This phase of the game introduces players to progressively challenging scenarios that enhance their understanding of core mechanics such as offensive maneuvers, defensive positioning, and adaptive strategy development.

**Total Levels:** 5 (C1-1 to C1-5)  
**Each level follows a best-of-three rounds system** (victory is achieved by winning 2 out of 3 rounds).  
**Rewards:** Experience Points (XP) & Zenith (ZNT) Game Currency

### EXPY SYSTEM (Progress XP)
- The EXPY system governs experience point (XP) accumulation, tracking player progression throughout the game.
- A minimum of 100 XP is awarded upon successful completion of a level.
- XP gained contributes directly to the player's level progression. For example, reaching 100/100 XP at Level 1 promotes the player to Level 2.
- Upon leveling up, XP resets to 0, with subsequent levels requiring an increased amount of XP.
- A penalty mechanism deducts XP, potentially resulting in a level decrease, if the player fails in a real battle.
- XP deductions are processed upon campaign conclusion.
- Player levels and XP totals are recorded and displayed on a leaderboard, supporting future matchmaking systems.

---

### Campaign 1-1 (First Real Battle)

> **Note:** To avoid an underwhelming experience, the dummy bot's difficulty has been marginally increased compared to previous tutorials.

**Objective:**
- Introduce players to their first combat experience against a mobile AI opponent.
- Evaluate player competency in movement control, attack execution, and basic strategy.
- Introduce the "Best of 3 Rounds" match format.

**Required:** Completion of all tutorial levels  
**Unlocks:** Campaign 1-2 — The Real Challenge Begins  
**Player Mode:** PvAI (Dummy Bot)  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- AI behavior is limited to basic movement patterns.
- AI does not exhibit aggressive behavior and attempts to remain within the arena boundaries.
- AI performs direct attacks without dash capability.
- Each round is 60 seconds in length. If no player is eliminated, victory is awarded based on proximity to the arena center.

**AI Characteristics:**
- Exhibits random, uncoordinated movement within the arena.
- Does not use dash or special attack functionalities.
- Lacks the intelligence to interpret player movements.

**Rewards:**  

+50 Zenith (ZNT)  
+100 XP  
**Starting Player Level:** Level 1 (0/100)  
**Level Advancement:** Progresses to Level 2  
**Ending Player Level:** Level 2 (0/200)

---

### Campaign 1-2 (The Real Challenge Begins)

**Objective:**
- Introduce a more aggressive AI that can perform dash attacks.
- Train players to anticipate and evade AI attack patterns.
- Test players' ability to choose the right moment for a counterattack.

**Requirement:** Complete Campaign 1.1 — First Real Battle  
**Unlocks:** Campaign 1.3 — Adaptive AI

**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Description:**
- The AI now utilizes basic strategies, such as waiting for the player to come closer before launching a dash attack.
- It moves at a standard speed and can perform dash moves with a defined cooldown.
- The AI does not attack randomly or follow a rigid pattern; instead, it assesses the distance to the player and performs a dash if the player is within range.

**AI Characteristics:**
- Begins using dash attacks against the player.
- Capable of staying in the arena longer by avoiding edges.
- Employs fundamental strategies like waiting for the right opportunity to attack.
- Dash ability has a cooldown to prevent overpowering behavior.

**Rewards:**

+75 Zenith (ZNT)
+150 XP

**Player Progress:**
- Starting Level: Level 2 (0/200)
- Level progression remains within Level 2
- Ending Level: Level 2 (150/200)

**Additional Technologies:**
- AI can only use dash when the player is within a specific range.
- Dash ability includes a cooldown to prevent repetitive use.
- Special animations indicate when the AI is preparing to dash (e.g., glowing effects or trajectory lines).
- Sound indicators help signal when the AI is about to strike.
- AI attempts to avoid arena edges and only attacks when there is a favorable opening.
- If the player attempts a direct assault, the AI may retreat briefly before launching a counterattack.

---

### Campaign 1-3 (Adaptive AI)

**Objective:**
- Introduce advanced AI behavior that interprets and adapts to player movement patterns.
- Challenge the player with unpredictability and reactive combat.
- Encourage development of multifaceted strategies over reliance on repetitive tactics.

**Required:** Completion of Campaign 1-2 — The Real Challenge Begins  
**Unlocks:** Campaign 1-4 — Survival Challenge  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- AI features enhanced response times and positional awareness.
- Capable of evasive maneuvers in addition to offensive strikes.
- Exploits player vulnerabilities, including:
  - Punishing overuse of dash during cooldown periods.
  - Attacking when the player nears the arena boundary.
  - Adjusting its trajectory to avoid repetitive attack angles.

**AI Characteristics:**
- Maintains a safe distance from arena edges.
- Predicts and counters common player behaviors.
- Employs shortened cooldowns for increased dash frequency.
- Exhibits greater aggression than prior AI levels.

**Rewards:**  

+100 Zenith (ZNT)  
+200 XP  
**Starting Player Level:** Level 2 (150/200)  
**Level Advancement:** Progresses to Level 3  
**Ending Player Level:** Level 3 (150/300)

**Additional Technologies:**
- Edge detection logic prevents AI self-elimination.
- AI makes real-time decisions to optimize offense and defense.
- Dash frequency increases relative to earlier stages.
- AI punishes repetitive behavior and passive gameplay.
- AI displays movement indicators to foreshadow dodge or strike intentions.

---

### Campaign 1-4 (Survival Challenge)

**Objective:**
- Teach players how to endure sustained offensive pressure.
- Introduce the "Safe Zone" as a defensive mechanic.
- Test the player's evasive capabilities without reliance on counterattacks.

**Required:** Completion of Campaign 1-3 — Adaptive AI  
**Unlocks:** Campaign 1-5 — The Final Test  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- AI adopts a high-aggression profile and performs continuous dash attacks.
- The player must remain within a designated "Safe Zone" for 60 seconds to succeed.
- Victory does not require defeating the AI but demands spatial awareness and evasive agility.

**AI Characteristics:**
- Uses dash consistently at the end of each cooldown cycle.
- Rapid movement with erratic direction changes to mislead the player.
- Tracks player location and adjusts targeting dynamically.
- Employs non-repetitive attack sequences.

**Rewards:**  

+125 Zenith (ZNT)  
+250 XP  
**Starting Player Level:** Level 3 (150/300)  
**Level Advancement:** Progresses to Level 4  
**Ending Player Level:** Level 4 (100/400)

**Additional Technologies:**
- Safe Zone visually indicated at arena center and must be occupied continuously.
- Leaving or being pushed from the zone results in failure.
- Visual alerts signal proximity to Safe Zone boundaries.
- AI benefits from reduced cooldowns.
- Constant attack sequences require uninterrupted player movement.
- Visual and audio warnings accompany AI dash attempts.
- Safe Zone glows and shifts color if player proximity nears boundary limits.

---

### Campaign 1-5 (The Final Test)

**Objective:**
- Challenge the player with the most formidable AI encountered in Campaign 1.
- Require mastery of all skills acquired throughout the campaign.
- Rigorously assess the player's patience, strategic planning, and critical decision-making in a high-stakes combat scenario.

**Required:** Completion of Campaign 1.4 — Survival Challenge  
**Unlocks:** Campaign Map 2 — Turn Modes  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The AI opponent now deploys every advanced technique presented throughout Campaign 1:
  - Demonstrates evasive maneuvers to avoid player dashes and retaliates when an opening is detected.
  - Analyzes the player’s attack patterns and adjusts its defensive strategy accordingly.
  - Maintains positional dominance at the center of the arena, making it more resistant to being pushed out.
  - Uses dash ability with precision for both offensive and defensive tactics.
- The player must secure victory in a single match consisting of three rounds against this high-level AI.
- While the difficulty mirrors that of Campaign 1-4, mere evasion is no longer a viable path to victory.

**AI Characteristics:**
- Employs refined defensive techniques, rendering it difficult to eliminate from the arena.
- Capitalizes on player missteps and executes counterattacks effectively.
- Continuously adapts its behavior based on the player's combat approach.
- Capable of luring the player into traps through deceptive movements, such as feigned aggression followed by sudden retreat to provoke errors.

**Rewards:**  

+150 Zenith (ZNT)  
+300 XP  
**Starting Player Level:** Level 4 (100/400)  
**Level Progression:** Level Up to Level 5  
**Ending Player Level:** Level 5 (0/500)

**Additional Technologies:**
- AI dynamically adjusts strategies in response to observed attack patterns from the player.
- Overuse of dash by the player prompts evasive maneuvers and precise counterattacks from the AI.
- A passive player triggers heightened aggression in AI behavior.
- A unique visual indicator signifies that this AI represents the ultimate challenge within Campaign 1.
- AI is engineered to exploit errors swiftly:
  - Miscalculated dashes by the player are immediately countered by AI evasion and reprisal.
  - Consistent proximity to the arena's edge results in escalated offensive pressure from the AI.
- The AI transitions fluidly between attack and defense based on real-time conditions.
- In response to aggressive player advances, the AI may retreat momentarily before executing a counterstrike.
- If cornered, the AI employs dash maneuvers to escape hazardous situations.

---
## Campaign II — Turn Modes

Upon completing Campaign I, the player enters Campaign II, which is designed to introduce and test two primary game modes: Fast Mode (Real-Time) and Strategic Mode (Turn-Based, STB). This campaign is intended to compel the player to adapt to both gameplay styles while facing enemies. The challenges progressively intensify with an increasing number of rounds.

**Total Levels:** 5 (C2-1 to C2-5)  
**Each level confronts the player with mid-level AI featuring different mechanisms per mode.**  
**Rewards:** XP & Zenith (ZNT) Game Coins

---

### Campaign 2-1 (Fast Reflex Test)

**Objective:**
- Train the player to engage in Fast (Real-Time) mode against faster and more aggressive AI.
- Emphasize the importance of reflexes, evasion, and momentum in real-time combat.
- Force the player to quickly read enemy movements.

**Required:** Complete all of Campaign I.  
**Unlocks:** Campaign 2-2 — Tactical Mindset  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- AI is less aggressive and slower than the AI in Campaign 1.5 but equally intelligent.
- The player must win 1 battle (3 rounds) against an aggressive AI that constantly attacks.
- AI will respond to player movement, chase them, and pressure them with dash attacks.
- Mistakes in reaction will be immediately exploited by the AI, so the player must stay focused throughout the battle.

**Rewards:**  

+100 Zenith (ZNT)  
+200 XP  
**Starting Player Level:** Level 5 (0/500)  
**Level remains:** Level 5  
**Ending Player Level:** Level 5 (200/500)

---

### Campaign 2-2 (Tactical Mindset)

**Objective:**
- Train the player to engage in Strategic (Turn-Based) mode.
- Teach the player to think ahead and anticipate enemy movement.
- Acquaint the player with the "Movement Preview" system prior to execution.

**Required:** Complete Campaign 2-1 — Fast Reflex Test  
**Unlocks:** Campaign 2-3 — Extended Battle  
**Player Mode:** PvAI  
**Turn Mode:** Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must win 1 battle (3 rounds) against a strategic AI that can learn from the player’s pattern.
- Each turn, both player and AI choose their actions simultaneously, then execute them.
- The AI will begin to recognize the player's decision-making patterns and adapt its strategy based on battle history.
- Errors in planning can be fatal, as the AI will exploit any predictable weakness.
- The player must apply more thoughtful calculations than in Fast Mode. There is no room for reflex-based errors as in Fast Mode. The player must analyze each AI move before selecting an action.

**AI Characteristics:**
- Memorizes the player’s movement patterns from previous Strategic Mode rounds and attempts to anticipate movements.
- Can choose between attacking, defending, or evading based on the player’s habits.
- If the player always uses dash at the start of a turn, the AI may evade first, then counterattack.
- If the player is overly defensive, the AI may increase its aggression to exploit the weakness.

**Rewards:**  

+125 Zenith (ZNT)  
+225 XP  
**Starting Player Level:** Level 5 (200/500)  
**Level remains:** Level 5  
**Ending Player Level:** Level 5 (425/500)

**Additional Technologies:**
- AI can read the player’s input pattern from previous rounds and adapt its strategy from that data.
  - If the player always opens with dash, AI may retreat first and counterattack.
  - If the player prefers long defensive periods, AI will increase aggression.
- AI features a "memory adaptation" system that stores at least the last 3 commands used by the player to inform its next move.
- "Movement Preview" is available to show a projected movement before confirmation.
- Before pressing "Confirm," the player sees a simulation of how their move may play out.
- This simulation helps the player understand potential threats and avoid critical errors.
- Although AI does not reveal its plan, this simulation encourages more careful decision-making by the player.
- AI can "feint" by using a defensive movement in one round and switching to full offense in the next.
- If AI detects a shift in the player's attack pattern, it will adapt its strategy accordingly. For example:
  - If an aggressive AI suddenly begins defending, the player knows it is attempting to read their new strategy.
  - If the AI starts dodging frequently, the player may be overusing the same attack pattern.
- AI features a color-coded status indicator:

  🔵 Blue → Defense mode (frequent evasion).  
  🔴 Red → Attack mode (frequent dash use).  
  🟡 Yellow → Analysis mode (AI is reading the player’s pattern).

These indicators offer the player a clue about the AI’s current playstyle, though the AI can change modes at any time.

---

### Campaign 2-3 (Extended Battle)

**Objective:**
- Train the player to endure longer battles.
- Introduce a more adaptive AI with broader strategy variation due to skill usage.
- Teach the player to manage cooldowns in fast-paced combat.

**Required:** Complete Campaign 2-2 — Tactical Mindset  
**Unlocks:** Campaign 2-4 — Think Before You Act  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must win 1 battle that now consists of 4 rounds instead of 3.
- AI frequently dodges and uses player’s dash cooldown as an opportunity to counterattack.
- AI now has access to the Boost skill, but only under certain conditions.
- AI uses Boost when it detects an opportunity to attack or evade a player’s strike.
- The player must now consider the possibility of AI using Boost to counterattack, while maintaining a patient and strategic approach. Starting too aggressively may hinder success in later rounds.

**AI Characteristics:**
- Possesses less predictable attack patterns.
- Uses dash more intelligently, both for offense and evasion.
- Adjusts movement speed based on distance from the player.
- Can use the Boost skill in specific situations (not every round).
- Uses Boost to strike vulnerable players or escape danger.
- AI’s skill cooldown is longer than the player’s to avoid overpowering.

**Rewards:**  

+150 Zenith (ZNT)  
+250 XP  
**Starting Player Level:** Level 5 (425/500)  
**Level increases to:** Level 6  
**Ending Player Level:** Level 6 (175/600)

**Additional Technologies:**
- AI’s dash cooldown is not fixed, but instead varies based on arena conditions.
- If AI is ahead (e.g., has won more rounds), dash cooldown is extended to maintain balance.
- If AI is behind, dash cooldown shortens to allow more aggression.
- AI uses Boost skill with a longer cooldown than the player.
- AI uses Boost only under specific conditions:
  - When the player is within direct attack range.
  - When the player overuses dash, allowing AI to close in with Boost.

---

### Campaign 2-4 (Think Before You Act)

**Objective:**
- Assess the player's capability in a longer Strategic (Turn-Based) combat scenario.
- Encourage players to think more carefully before making decisions.
- Introduce an AI opponent capable of using skills within the Strategic (Turn-Based) mode.

**Required:** Completion of Campaign 2.3 — Extended Battle  
**Unlocks:** Campaign 2.5 — Ultimate Strategic Battle  
**Player Mode:** PvAI  
**Turn Mode:** Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must win one match consisting of four turn-based rounds.
- The AI now possesses the ability to use Boost under certain conditions.
- Boost is only utilized when:
  - The AI aims to catch a player who remains defensive for too long.
  - The AI needs to evade a direct attack from the player.
- The player must analyze the AI’s strategies and can no longer rely on repetitive patterns.

**AI Characteristics:**
- Exhibits greater intelligence in waiting for optimal moments to strike.
- Capable of choosing between offense and defense based on the player’s positioning and behavior.
- Uses a “pattern recognition” strategy to find openings in the opponent’s movements.
- Employs Boost only under specific conditions (not in every round).
- Boost is used to chase or evade rather than as a direct offensive tool.

**Rewards:**  

+175 Zenith (ZNT)  
+275 XP  
**Starting Player Level:** Level 6 (175/600)  
**Level remains:** Level 6  
**Ending Player Level:** Level 6 (450/600)

**Additional Technologies:**
- AI demonstrates improved patience and tactical judgment in choosing when to strike.
- AI includes a "memory tracking" system that records the last 3–4 player moves to identify exploitable patterns.
- AI features a "situational awareness" mechanism to determine:
  - Defensive Mode: When the player is overly aggressive or frequently dashes.
  - Offensive Mode: When there are vulnerabilities in the player's strategy (e.g., during cooldowns).
- For now, AI only has access to Boost. The Stone skill remains locked until Campaign 2.5.
- AI uses Boost conditionally, not randomly.

---

### Campaign 2-5 (Ultimate Strategic Battle)

**Objective:**
- Challenge the player with the most intelligent AI in Turn-Based mode.
- Compel the player to think deeply and anticipate AI strategy shifts.
- Confirm the player’s mastery of all Turn-Based mechanics introduced in Campaign 2.

**Required:** Completion of Campaign 2.4 — Think Before You Act  
**Unlocks:** Campaign Map 3 — Control Modes  
**Player Mode:** PvAI  
**Turn Mode:** Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must win a five-round match, during which the AI can deploy both Boost and Stone to enhance its tactics.
- The AI recalls player behavior from previous rounds and adjusts its strategy accordingly, including timing the use of skills to exploit weaknesses.
- If the player frequently uses dash or maintains a defensive posture, the AI may use Boost to chase or Stone to launch a powerful counterattack.
- Skills deployed by the AI are accompanied by distinct audio-visual effects, alerting the player and offering a chance to anticipate strategic maneuvers.
- The AI may hold back skill usage until a decisive moment, such as a final round or when trailing in points.

**AI Characteristics:**
- Memorizes at least the last 3–5 rounds to identify player trends.
- Quickly adapts if the player changes strategy unexpectedly.
- Capable of baiting the player with a repetitive pattern, then shifting tactics in subsequent rounds.
- Uses Boost under certain conditions for chasing or evading.
- Employs Stone to push the player out of bounds when a strategic opportunity arises.
- If the AI detects excessive passivity, it escalates its aggression.
- If the player attacks early in every turn, the AI is more likely to block or dodge first, then retaliate.

**Rewards:**  

+200 Zenith (ZNT)  
+300 XP  
**Starting Player Level:** Level 6 (450/600)  
**Level increases to:** Level 7  
**Ending Player Level:** Level 7 (150/700)

**Additional Technologies:**

- The AI is capable of using Boost and Stone skills under certain conditions, but not in every round to maintain balance.
- Skill cooldowns for the AI are longer than those for the player, though shorter compared to Campaign 2.4.
- Each skill is accompanied by clear visual and audio indicators, enabling players to anticipate when an AI ability is about to be activated.
- When the AI is in a leading position, it tends to be more conservative in deploying its skills, preserving them for more critical moments.
- Conversely, when the AI is at a disadvantage, it becomes significantly more aggressive, using skills in rapid succession to attempt a comeback.
- The AI has the ability to strategically "bait" the player into making mistakes—for instance, by pretending to adopt a defensive stance before quickly launching a counterattack when the player lets their guard down.
- During the final round, especially when the match score is tied 2-2, the AI will noticeably increase its aggression and intensity, pushing hard to secure victory.

---
## Campaign 3 — Control Modes

After completing Campaign 2, the player advances to Campaign 3, which focuses on how players control their robots while introducing the various control methods: UI Button (Manual), Live Command (Direct Input), and AI Script. Players are required to master each control mode under different battle conditions.  
**Total Levels:** 5 (C3-1 to C3-5)  
**Each level uses a best-of-3 rounds system** (win 2 out of 3 rounds to succeed).  
**Rewards:** XP & Zenith (ZNT) Game Coins

---

### Campaign 3-1 (Master of Control)

**Objective:**
- Train players to use UI Button controls in real-time battles.
- Familiarize players with AI that can read their button input patterns.
- Face AI that has access to Boost and Stone to enhance the challenge.

**Required:** Completion of all Campaign 2 levels  
**Unlocks:** Campaign 3.2 — Command & Conquer  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must win one battle consisting of three rounds using manual control (UI Button).
- The AI can use Boost and Stone under certain conditions.
- The AI exhibits higher speed and aggression compared to AIs from the previous campaign.
- The AI can read button input patterns from the player, such as:
  - If the player uses dash too frequently, the AI will begin anticipating and dodging it.
  - If the player presses the attack button with a predictable rhythm, the AI will attempt to disrupt this pattern.

**AI Characteristics:**
- The AI now has access to Boost and Stone skills under specific conditions.
- Boost is used if:
  - The player is overly defensive.
  - The AI sees an opportunity for a swift attack or to chase the enemy.
  - The AI is in the final round and seeks to pressure the player more aggressively.
- Stone is used if:
  - The player is too close to the edge of the arena, allowing the AI to capitalize on knockback.
  - The AI attempts a decisive attack to win.
  - The AI detects that the player's dash is overused and creates space using Stone.

**Rewards:**  

+125 Zenith (ZNT)  
+250 XP  
**Starting Player Level:** Level 7 (150/700)  
**Level Progression:** No level up  
**Ending Player Level:** Level 7 (400/700)

---

### Campaign 3-2 (Command & Conquer)

**Objective:**
- Teach players how to use Live Command in real-time battles.
- Introduce the concept of command cooldown to prevent careless instruction.
- Ensure that players understand basic command syntax before facing more difficult AI.

**Required:** Completion of Campaign 3.1 — Master of Control  
**Unlocks:** Campaign 3.3 — Control Evolution  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** Live Command

**Descriptions:**
- The player must win one battle consisting of three rounds using Live Command.
- The player must type commands accurately and in a timely manner for the robot to move and attack the enemy.
- The AI in this level is still fairly passive but will occasionally attack to test the player's reflexes.
- The player can use a variety of commands, now expanded with advanced command combos:

  **Basic Movement Commands:**
  - "MOVE FORWARD" → The robot moves forward.
  - "TURN LEFT" → The robot turns left.
  - "TURN RIGHT" → The robot turns right.
  - "STOP" → The robot halts in place.

  **Dash & Speed Commands:**
  - "DASH NOW" → The robot performs an immediate dash forward.
  - "DASH LEFT" → The robot slightly turns left while dashing.
  - "DASH RIGHT" → The robot slightly turns right while dashing.

  **Skill Commands:**
  - "USE BOOST" → The robot gains an extra dash speed for 1 second.
  - "USE STONE" → The next collision attack will be stronger, knocking the enemy farther.

- The player has 5 seconds to enter the command before the turn is executed.
- Typing errors will result in execution delays. For instance, if the player types "MOV FORWARD" instead of "MOVE FORWARD," the robot will stand still for 0.5 seconds before accepting a new command.
- "TURN LEFT" without "MOVE FORWARD" will not move the robot. The player must understand command combinations to ensure proper robot movement.

**AI Characteristics:**
- Although it lacks skills, the AI is still intelligent.
- The AI will learn from the player’s input patterns and avoid predictable behavior.
- If the AI observes the player using only "MOVE FORWARD" repeatedly, it will move sideways to avoid it.
- If the AI sees the player overusing "DASH," it will stop moving to make the player overshoot and leave the arena.
- The AI may wait for the right moment to strike if the player pauses frequently.

**Rewards:**  

+150 Zenith (ZNT)  
+275 XP  
**Starting Player Level:** Level 7 (400/700)  
**Level Progression:** No level up  
**Ending Player Level:** Level 7 (675/700)

**Additional Technologies:**
- The player has only 5 seconds to input commands before execution.
- If the player is late, the robot will remain idle.
- The robot will display the last command executed, allowing the player to evaluate the effectiveness of their strategy.
- If the player uses "USE BOOST," a "Boost Activated!" indicator appears above the robot.
- "USE BOOST" has a 20-second cooldown, preventing spam.
- "USE STONE" can only be used once per round, encouraging strategic use.
- Players can combine commands, for example:
  - "TURN LEFT" + "DASH NOW" → The robot slightly turns left and dashes forward.
  - "MOVE FORWARD" + "USE BOOST" → The robot speeds forward with increased velocity.

---

### Campaign 3-3 (Control Evolution)

**Objective:**
- Test the player’s ability to design turn-based strategies using Live Command.
- Challenge the player against AI capable of bluffing, deceiving, and altering strategies each round.
- Force the player to rely on more than one strategy, as the AI will quickly adapt.

**Required:** Complete Campaign 3.2 — Command & Conquer  
**Unlocks:** Campaign 3.4 — From Hands to Code  
**Player Mode:** PvAI  
**Turn Mode:** Strategic (Turn-Based Mode, STB)  
**Control Mode:** Live Command

**Descriptions:**
- The player must win one match consisting of 3 rounds using Live Command in Turn-Based Mode (STB).
- The AI is now capable of deceiving the player with fake movements.
- Each turn, the AI may bluff or bait the player into making a mistake.
- The AI becomes more aggressive during the final round, leveraging patterns detected from earlier rounds.

**AI Characteristics:**
The AI in this stage operates in three primary modes:
- **Defensive Mode** → If the AI detects that the player frequently attacks first, it will retreat or reposition to avoid damage.
- **Offensive Mode** → If the player is too defensive, the AI becomes more aggressive, closing the gap and forcing engagement.
- **Trap Mode** → If the AI identifies attack patterns, it pretends to take certain actions while setting up a counterattack.

**Gameplay Scenario Examples:**
- When the player enters the command "MOVE FORWARD," the AI may feign retreat by stepping back, only to suddenly dash forward and launch an attack on the next turn—timed precisely after the player commits to a "DASH."
- If the player repeatedly uses the "DASH" command, the AI will begin to recognize this pattern and adjust its behavior, choosing to defend for longer periods before executing a counter-strike.
- At times, the AI may intentionally skip a move during its turn, creating uncertainty and tricking the player into misjudging the next action.

**Rewards:**  

+175 Zenith (ZNT)  
+300 XP  
**Starting Player Level:** Level 7 (675/700)  
**Level Progression:** Level Up to Level 8  
**Ending Player Level:** Level 8 (275/800)

**Additional Technologies**

- The Live Command feature includes a "Preview Mode," which allows players to visualize a simulated movement path before confirming their actions.
- Players are able to assess the estimated trajectory and impact of their commands prior to turn execution.
- If the projected outcome does not align with their intended strategy, players can revise their commands before final confirmation.
- Repetitive command patterns by the player will be analyzed by the AI, which will adapt accordingly to counter such strategies.
- The AI is capable of dynamically switching between Defensive Mode, Offensive Mode, and Trap Mode based on observed player behavior.
- Certain commands—such as "DASH"—cannot be used in consecutive turns to promote strategic variety.
- When the player uses "USE BOOST," this ability will trigger an extended cooldown period before it becomes available again.
- The AI can remember frequently used commands from the last 2–3 turns, enhancing its ability to anticipate and respond to the player’s gameplay patterns.

---

### Campaign 3-4 (From Hands to Code)

> **Note:** Dummy bot difficulty is adjusted to be more challenging than in the tutorial.

**Objective:**
- Teach the player how to modify AI scripts to capture or chase the enemy AI.
- Familiarize the player with autonomous AI movement without direct control.
- Introduce a greater challenge with a smarter AI enemy capable of evading contact.

**Required:** Complete Campaign 3.3 — Control Evolution  
**Unlocks:** Campaign 3.5 — Beyond Manual Control  
**Player Mode:** PvAI  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** AI Script (Template Provided)

**Descriptions:**
- The player is provided a functional base AI script, which can be modified for better performance.
- The Dummy AI is harder to defeat than in the tutorial, frequently dodging and moving unpredictably.
- The player's script must efficiently close in on the Dummy AI before the timer expires.
- Without optimization, the robot may move aimlessly and fail to push the enemy out.

**AI Characteristics:**
The Dummy AI follows a unique behavior pattern:
- Moves away if the player gets too close.
- Turns around if near the arena edge to avoid falling.
- Moves in zig-zag or circular patterns to evade capture.
- Does not counterattack.

The player must edit the script to optimize their robot’s pursuit strategy.

**Basic Script Example (Provided Template):**
> add script

**Players can modify the script to improve it, such as:**
- Adding responses to enemy movement patterns.
- Implementing conditions to avoid the arena boundary.

**Rewards:**  

+200 Zenith (ZNT)  
+325 XP  
**Starting Player Level:** Level 8 (275/800)  
**Level remains:** Level 8  
**Ending Player Level:** Level 8 (600/800)

**Additional Technologies:**
- The system reports script errors.
- If a script error occurs, the robot either remains idle or moves randomly, and displays visual feedback.
- Players can view their robot’s last executed command to evaluate strategy effectiveness.
- A simple debugger helps identify script issues. If execution fails, system messages include:
  - "Error: Robot cannot detect enemy."
  - "Warning: Robot is spinning in place too often!"
- An "Edit & Retry" button is provided, but with fewer retries than in the tutorial.
- Players are allowed three attempts to revise their script before battling.
- After each match, the system provides a performance report. Sample reports:
  - "Robot approached the enemy 5 times, but failed to attack due to unmet conditions."
  - "Robot kept spinning in the arena center without closing in on the enemy. Consider revising movement strategy."

---

### Campaign 3-5 (Beyond Manual Control)

**Objective:**
- Ensure the player understands AI mechanics in Turn-Based Mode.
- Teach that AI scripting involves both offensive and defensive logic.
- Test the player’s ability to develop adaptable AI strategies against smarter enemies.

**Required:** Complete Campaign 3.4 — From Hands to Code  
**Unlocks:** Campaign Map 4 — Player Modes  
**Player Mode:** PvAI  
**Turn Mode:** Strategic (Turn-Based Mode, STB)  
**Control Mode:** AI Script (Template Provided)

**Descriptions:**
- The player must win one match in 3 rounds using an AI Script in Turn-Based Mode (STB).
- The enemy AI now has scripts capable of reading player patterns and adjusting strategies each turn.
- If the player always attacks first, AI will increasingly defend.
- If the player becomes passive, AI will ramp up its aggressiveness.
- Both AI and player submit commands simultaneously each turn before execution.
- Poor planning can be exploited immediately by the AI.
- "DASH" cannot be used consecutively without cooldown.
- "USE BOOST" has a longer cooldown than other commands.

**AI Characteristics:**
- Frequently evades or defends against aggressive players.
- Increases offense if the player stays overly defensive.
- Learns and counters repetitive player strategies.
- Cannot use skills in easy mode.

**Rewards:**  

+225 Zenith (ZNT)  
+350 XP  
**Starting Player Level:** Level 8 (600/800)  
**Level Progression:** Level Up to Level 9  
**Ending Player Level:** Level 9 (150/900)

**Additional Technologies:**
- If player AI scripts have errors, the game provides reports such as:
  - "Error: AI lacks close-range strategy."
  - "Warning: AI is overly defensive and never attacks."
- Players can review their matches to evaluate whether their AI script functioned effectively or needs refinement.

---
## Campaign 4 — Player Modes

In Campaign 4, the player will be tested across various game modes to ensure their readiness for a wide range of combat scenarios. This campaign emphasizes multiplayer engagement and experimentation with different roles in battle. Players are expected to play as human-controlled players, AI, and even spectate AI-versus-AI battles. Campaign 4 will also introduce online and competitive modes, pushing players beyond their comfort zones.

**Total Levels:** 5 (C4-1 to C4-5)  
**Rewards:** XP & Zenith (ZNT) Game Coins

---

### Campaign 4-1 (Multiplayer Mayhem)

**Objective:**
- Familiarize the player with local multiplayer mode.
- Train the player to face unpredictable opponents unlike AI.
- Encourage players to explore diverse PvP strategies.

**Required:** Completion of all Campaign 3.  
**Unlocks:** Campaign 4.2 — Online Challenger  
**Player Mode:** PvP (Player vs Player, Local Multiplayer)  
**Turn Mode:**
  - Fast (Real-Time Mode)  
  - Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must complete 2 local multiplayer (PvP) matches to finish this campaign.
- Two players can battle on the same screen, sharing a keyboard or using separate joysticks.
- Each round lasts 60 seconds or until one robot is eliminated from the arena.
- No AI is present in this mode; only the players' skills determine the outcome.
- Players may select either Fast Mode or Strategic Mode before starting.
- If no second player is available:
  - The game provides an alternative mode where the player can control both robots using two sets of controls.
  - This mode allows practice in switching between characters to understand PvP mechanics.

**Strategies to Use:**
- **Aggressive Attack:** Utilize rapid dashes to pressure the opponent from the start.
- **Defensive Strategy:** Stay centered in the arena and wait for the opponent to make a mistake.
- **Deceptive Movements:** Employ spin techniques or back-and-forth movement to bait the opponent out of the arena.

**Rewards:**  

+200 Zenith (ZNT)  
+300 XP  
**Starting Player Level:** Level 9 (150/900)  
**Level remains:** Level 9  
**Ending Player Level:** Level 9 (450/900)

**Additional Technologies:**
- Stable and responsive local multiplayer system.
- Player inputs must be responsive with no delay.
- Dual input system recognition.
- Player indicators (Player 1 & Player 2) displayed on screen.
- Player names or icons appear above their respective robots.
- Differentiated HUD colors and effects for Player 1 and Player 2.
- Alternative mode for solo play to complete the campaign.
- Dual control available for controlling both robots.
- Post-match battle statistics include:
  - Number of dashes executed.
  - Arena survival time.
  - Total successful attacks.
  - Attack accuracy statistics.
- Scoreboard displayed at the top of the screen during matches.

---

### Campaign 4-2 (Online Challenger)

**Objective:**
- Introduce players to online multiplayer mode.
- Teach players how to compete in a networked environment with latency.
- Test players' readiness to face more dynamic strategies from human opponents worldwide.

**Required:** Completion of Campaign 4.1 — Multiplayer Mayhem  
**Unlocks:** Campaign 4.3 — Proving Ground  
**Player Mode:** PvP (Player vs Player, Online Multiplayer)  
**Turn Mode:**
  - Fast (Real-Time Mode)  
  - Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Descriptions:**
- The player must complete one full online multiplayer match.
- The matchmaking system finds opponents with balanced skill levels for fairness.
- Matches are based on leaderboard rankings.
- If the player’s connection is unstable, a warning is issued before the match starts.
- Victory requires winning 2 out of 3 rounds.
- If the opponent disconnects, the player wins automatically but receives only one-third of the original rewards.
- No AI substitutes the opponent in online competitive mode.

**Strategies to Use:**
- **Rapid Adaptation:** The enemy player is an unfamiliar opponent whose actions cannot be predicted, so the player must adjust their strategy in every match.
- **Cooldown Awareness:** Since the enemy is a real player, they can observe the player's movement patterns and adapt their strategy accordingly.
- **Connection Management:** The player must ensure their connection is stable enough to avoid lag during matches.

**Rewards:**  

+250 Zenith (ZNT)  
+350 XP  
**Starting Player Level:** Level 9 (450/900)  
**Level remains:** Level 9  
**Ending Player Level:** Level 9 (800/900)

**Additional Technologies:**

- A matchmaking system pairs players with opponents of similar skill levels. Players will not face enemies who are significantly stronger or weaker, ensuring balanced gameplay.
- An integrated leaderboard system tracks online victories. Players who consistently win will achieve higher rankings on the board.
- Online battle statistics are recorded in each player's profile, providing detailed performance insights.
- The matchmaking algorithm uses leaderboard data, factoring in win rate, total matches played, and player level to determine fair matchups.
- A latency (ping) indicator is displayed on-screen to inform players of their connection quality. The indicator uses color codes:
  - 🟢 Green (Ping < 50ms): Stable connection, smooth gameplay.
  - 🟡 Yellow (Ping 50–150ms): Minor lag, but still playable.
  - 🔴 Red (Ping > 150ms): Poor connection; players are advised to improve their network.
- An anti-AFK system ensures that opponents are actively participating in the match:
  - If the enemy remains inactive for 10 seconds, a warning is triggered.
  - If inactivity continues for 20 seconds, the player is declared the winner by default.
- Rage quit detection and reward compensation system:
  - If the enemy exits the match before it concludes, the player is still granted a win but only receives 30% of the ZNT and XP rewards.
  - If the player quits prematurely, they incur a penalty and receive no rewards.

---

### Campaign 4-3 (Proving Ground)

**Objective:**
- Challenge the player with more advanced, faster, and smarter AI.
- Validate that the player can defeat AI with near-human skill levels.
- Reassess the player's ability to counter AI pattern recognition.

**Required:** Completion of Campaign 4.2 — Online Challenger  
**Unlocks:** Campaign 4.4 — AI Takeover  
**Player Mode:** PvAI (Player vs Advanced AI)  
**Turn Mode:**
  - Fast (Real-Time Mode)  
  - Strategic (Turn-Based Mode, STB)  
**Control Mode:** UI Button (User Interface Controls)

**Description:**
- The player must win 1 out of 3 rounds against a high-level AI.
- After facing real opponents in multiplayer mode, the player returns to PvAI mode to assess their progress.
- Unlike AIs from previous campaigns, this AI utilizes more intelligent strategies, is capable of reading player patterns, and uses Boost and Stone skills with strategic precision.
- Players must treat this AI as though they are facing a real human opponent.

**AI Characteristics:**
- Adaptive AI capable of identifying player patterns.
- Utilizes a Memory Tracking system that records the last 3 rounds to recognize attack habits.
- Able to use Boost strategically:
  - To close in on passive players.
  - To dodge attacks when players are overly aggressive.
  - Will avoid using Boost when it provides no tactical advantage.
**Examples of Boost Usage by AI:**
    - If the player stays near the edge of the arena → AI uses Boost to close in and push them out.
    - If the player remains too passive in the center → AI uses Boost to force close combat.
    - If the player has just used Dash and is on cooldown → AI uses Boost to launch a counterattack.
- Capable of using Stone with intelligent timing:
  - Only activates Stone when detecting close-range threats.
  - Waits until the player enters a specific radius before triggering Stone.
  - If the player does not approach, AI withholds Stone and adopts alternative strategies.
**Examples of Stone Usage by AI:**
    - If the player tries to push the AI off the arena → AI activates Stone to bounce them back.
    - If the AI is near the edge and the player approaches → AI uses Stone to delay and retreat.
    - If the player frequently uses Dash → AI saves Stone for a precise counter.
- Positional awareness to stay within the safe zone:
  - When near the edge, AI rotates or uses Boost to return to the center.
  - If pressured near the edge, AI adopts a more defensive stance and seeks an escape route.
  - If AI detects it is within 1 unit of the edge, it prioritizes movement away from danger.
  - When chased to the edge, AI may bait the player into using Dash, then dodge with a quick spin.
  - If Stone is used near the edge, AI immediately retreats to the center once the effect is active.
- AI can play defense or offense based on the situation
- Ability to switch between offensive and defensive modes:
  - If the player attacks too often, AI keeps distance, dodges, and uses Stone.
  - If the player avoids too much, AI becomes more aggressive using Boost and Dash.
  - If AI is behind in score, it takes more risks in attack.
  - If AI is leading in score, it becomes more defensive to protect its advantage.

**Rewards:**

+300 Zenith (ZNT)
+400 XP
**Starting Level:** Level 9 (800/900)
Player advances to Level 10
**Ending Level:** Level 10 (200/1000)

**Additional Technologies:**
- AI is equipped with enhanced adaptability and strategic skill usage.
- Memory Tracking system to recall player movement patterns over previous rounds.
- To increase the challenge, skill indicators appear 1 second before activation, allowing players to react.
- Players can review their matches to better understand AI behavior and devise ways to defeat it.

---

### Campaign 4-4 (AI Takeover)

**Objective:**
- Validate the player's ability to develop AI scripts capable of defeating beginner human opponents.
- Instruct the player on how AI functions in real combat scenarios against human behavior.
- Evaluate the player's script for flexibility against diverse opponent strategies.

**Required:** Completion of Campaign 4.3 — Proving Ground  
**Unlocks:** Campaign 4.5 — Battle of the Machines  
**Player Mode:** AI vs Newbie Player (Player-scripted AI vs Human)  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** AI Script

**Description:**
- In Campaign 4.4, players no longer control their robots directly; instead, they take on the role of AI developers.
- Players must write their own AI scripts and upload them through the AI Submission System to observe how their AI performs against a beginner-level human player.
- The AI competes in a full 3-round match against a real player.
- Manual control is disabled; only the AI's logic will determine the outcome.
- If the AI lacks sufficient intelligence, the human opponent can easily defeat it.
- Players must ensure their AI is flexible and adaptable to counter various human strategies.
- After each match, players can analyze their AI’s performance using the Replay Mode and debugging tools.

**How Does the Human Opponent Work?**
- The opponent is a beginner player who is still learning the game's mechanics.
- The human player uses manual controls and can respond to AI movements.
- If the AI becomes predictable, the human opponent can quickly identify its weaknesses and exploit them.

**What Must the AI Be Capable Of?**
- The AI must be smart enough to interpret human movement patterns.
- If the AI relies solely on one tactic, human players will eventually learn to counter it.
- The AI must be able to shift between offensive and defensive strategies based on the human opponent’s playstyle.

**Rewards:**

+350 Zenith (ZNT)
+450 XP
**Starting Level:** Level 10 (200/1000)
Level does not increase
**Ending Level:** Level 10 (650/1000)

**Additional Technologies:**
- The AI Submission System has been upgraded for faster and more responsive script execution.
- AI scripts are executed immediately after submission with no delay.
- If there are any coding errors, the system provides clear notifications to help with debugging.
- Replay Mode allows players to view their matches against human opponents for better analysis.
- Replays can be fast-forwarded or slowed down for more in-depth review.
- An improved debugging system identifies script weaknesses and suggests what needs to be fixed.
- Players can view match statistics such as successful hits, AI reaction time, and skill usage efficiency.
- A ranking system displays the best-performing AIs in this mode.
- Visual indicators are provided when the AI shifts between defensive and offensive behavior during a match.

---

### Campaign 4-5 (Battle of the Machines)

**Objective:**
- Enable players to observe AI-vs-AI combat without human intervention.
- Teach players how AI makes decisions in combat scenarios.
- Help identify strengths and weaknesses of AI logic.
- Provide opportunities to evolve and challenge top-tier AI.

**Required:** Completion of Campaign 4.4 — AI Takeover  
**Unlocks:** Game Mode Multiplayer  
**Player Mode:** AI vs AI (Player-scripted AI vs Other Players’ AI)  
**Turn Mode:** Fast (Real-Time Mode)  
**Control Mode:** AI Script

**Description:**
- In this campaign, two AIs developed by two different players will face off in AIvAI mode.
- Players will not have direct control but will instead observe and analyze how their AI competes against another player's AI.
- Each match consists of three full rounds, and the first AI to win two rounds is declared the winner.
- The analytics system will record how the AI secured its victory, highlighting key strategies used and the weaknesses of the opposing AI.
- If the default AI proves too weak, players are encouraged to refine their scripts and challenge other AIs.
- Players have the option to assign different scripts for each round to adapt their strategy.

**Strategies that AI Can Use:**
- **Offensive Strategy:** The AI maintains constant pressure on the enemy, using Boost to close distance and Dash to push the opponent out of the arena.
- **Defensive Strategy:** The AI waits for the right moment, evades attacks, and uses Stone to trap the enemy.
- **Adaptive Strategy:** The AI alters its behavior based on what the enemy AI did in the previous round.

**Rewards:**

+400 Zenith (ZNT)
+500 XP
**Starting Level:** Level 10 (650/1000)
Player levels up
**Ending Level:** Level 11 (150/1500)

**Additional Technologies:**
- An advanced analytics system tracks how each AI achieves victory.
- After each match, players can view detailed statistics such as:
  - Number of times Boost or Stone was used.
  - Frequency of successful evasive maneuvers.
  - Primary strategy the AI relied on to win.
- If players identify flaws in their AI, they can revise their scripts and rematch, enabling continuous AI development.
- A leaderboard highlights the top-performing AIs in this mode.
- Players can browse the list of top-ranked AIs and analyze their behaviors.
- If a player's AI performs exceptionally well, it can climb the leaderboard and become a top contender that other players aim to defeat.

---
## Multiplayer Mode — Ranked Matchmaking & Penalty System

- Upon completing Campaign 4, the Multiplayer Mode becomes available. 
- Players can engage in PvP, PvAI, and AIvAI through a ranked matchmaking system. 
- This system determines fair opponents based on performance and leaderboard rankings. 
- A defeat penalty system is also applied to maintain competitiveness. 
- Exclusive rewards are only accessible through this mode.

Multiplayer Mode includes three core game types:
1. **PvP (Player vs Player)** → Players battle each other directly in either Real-Time or Turn-Based modes.
2. **PvAI (Player vs AI)** → Players face increasingly challenging AI based on their current ranking.
3. **AIvAI (AI vs AI)** → Players pit their AI scripts against either game AI or other players’ AI in automated battles.

---

### Matchmaking System

- Players are matched with opponents based on **Leaderboard Rank**.
- The system searches for opponents with the same rank to ensure fairness.
- If no match is found within a few seconds, it expands the search to one rank above or below.
- If still no opponent is available within a defined time, the player will face AI scaled to their rank.

---

### Leaderboard & Ranking System

- Every victory and defeat directly influences a player's position on the leaderboard.
- Players cannot fall below Level 11 in terms of XP. Demotion to Level 10 or lower is not possible.
- Each loss results in a 10% deduction from the XP that would have been earned from a win at the same rank.
- Defeating an opponent with a higher rank grants an additional 10% XP bonus.
- Losing to a lower-ranked opponent results in an additional 5% XP penalty.

#### XP Gain/Loss per Match by Rank:
![Image](https://github.com/user-attachments/assets/097c0d79-ca9f-4e50-9c84-0a5c6fd01552)

---

### Defeat Penalty System

**Mechanics:**
- Lost XP is calculated as 10% of the XP gained per win in the corresponding rank.
- XP will not decrease beyond the level’s minimum XP threshold.
- If the player is **AFK** or **disconnects**, the XP penalty is **doubled**.

**Loss Penalty Examples by Rank:**

- **Bronze** → Win: +250 XP | Loss: -25 XP
- **Silver** → Win: +750 XP | Loss: -75 XP
- **Gold** → Win: +1500 XP | Loss: -150 XP
- **Platinum** → Win: +2500 XP | Loss: -250 XP
- **Diamond** → Win: +3500 XP | Loss: -350 XP

> **Note:** If a player disconnects or goes AFK during a match, the XP penalty is doubled.  
> *Example: A player in Gold rank loses due to AFK → -300 XP!*

---
### Exclusive Multiplayer Mode Rewards System

**Rewards for Victors in Multiplayer Mode**
![Image](https://github.com/user-attachments/assets/3c355fe0-4960-49c9-80ed-71ff520441a0)

> **Note:**- The examples above serve as general guidelines; exact rewards will be adjusted according to the player’s current tier.

**Additional Bonuses (Weekly & Monthly Leaderboards):**

- **Weekly:** The top 10 players each week will receive bonus XP and Zenith (ZNT).
- **Monthly:** The top 3 players each month will be awarded exclusive items for customizing their AI.
- Leaderboards are updated in real-time to reflect current rankings.

