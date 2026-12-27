# ♟️ Board-Games — Complete Chess Game Overhaul & Upgrade

You are working on an existing chess game project. Your task is to perform a **major UI/UX redesign, visual upgrade, AI improvement, and codebase restructuring** while preserving every existing feature and maintaining the game's original identity.

I want this to feel like a premium, immersive chess experience with polished 2D and 3D gameplay, intelligent AI opponents, satisfying sound effects, and a full-screen match interface.

**IMPORTANT: Do not rebuild the project from scratch.** First inspect the entire existing codebase, understand how its systems work, and then carefully upgrade the existing implementation.

---

## 1. Full-Screen Gameplay & Match Experience

The most important UI change is how the game transitions from its setup screen into an actual match.

### Before the match:

- Keep the existing right-side game configuration options, but improve their appearance and organization to not be available / visible when the match is on the options are showed before a match.
- Present all match settings before the game begins.
- Allow players to configure their preferred game mode, board perspective, difficulty, time controls, and other existing options.
- Add a polished Start Game button.
- Make the setup screen visually consistent with the chess theme.

### After the match begins:

- Transition into a completely immersive, full-screen chess interface.
- The chessboard should become the primary focus and occupy as much available screen space as possible.
- Remove the right-side configuration panel and all unnecessary setup options.
- Do not leave the game confined to its current small container or partial-screen layout.
- Retain only essential in-game controls, such as:
  - Resign.
  - Save and exit
  - Restart or request a rematch where appropriate.
  - Sound settings.
  - Exit match.
  - Other genuinely necessary gameplay controls.

The transition between setup and gameplay should feel smooth and intentional, with polished animations rather than an abrupt layout change.

Ensure the full-screen layout works across desktop, laptop, and smaller displays.

---

## 2. Major Chessboard & Chess Piece Redesign

Give the chessboard and pieces a substantial visual upgrade.

### Chess pieces:

- Replace or improve the existing chess piece designs.
- Make the pieces look more sophisticated, detailed, and visually appealing.
- Improve their silhouettes, proportions, materials, textures, and overall presentation.
- Ensure both white and black pieces are immediately distinguishable.
- Give the pieces a premium, polished appearance without making them look overly futuristic or cartoonish.
- Ensure every piece remains recognizable and follows traditional chess conventions.

### Chessboard:

- Improve the board's materials, squares, borders, depth, and overall finish.
- Make the board look more refined and immersive.
- Improve the contrast between light and dark squares.
- Ensure the board remains easy to read during actual gameplay.

**Visual direction:** Maintain a sophisticated chessboard atmosphere. I want the game to feel like a premium traditional chess experience, not a completely different genre or an overly futuristic game.

---

## 3. Improve the 3D Chess Experience

Perform a substantial upgrade to the existing 3D rendering system.

Focus on:

- More realistic and detailed chess pieces.
- Improved lighting and shadows.
- Better material quality and reflections.
- More balanced ambient lighting.
- Improved depth perception.
- Better camera positioning and perspective.
- Smooth camera transitions.
- More polished piece movement animations.
- Improved visual clarity during gameplay.

### Lighting adjustments:

The current 3D presentation needs more vibrant and visible chess pieces.

Adjust the lighting to:

- Make the pieces stand out against the board.
- Improve visibility of darker pieces.
- Introduce subtle highlights and realistic shadows.
- Improve material definition without washing out the board.
- Preserve the traditional chess atmosphere.

Avoid excessive bloom, exposure, brightness, or dramatic lighting that makes the board difficult to see.

The objective is to make the pieces look more vibrant, detailed, and three-dimensional while preserving the original board-game aesthetic.

Also ensure the 3D experience performs smoothly without unnecessary GPU or CPU usage.

---

## 4. Chess Sound Effects & Audio Experience

Introduce a complete but tasteful chess audio system.

Find or implement high-quality chess sound effects that make gameplay feel more satisfying and immersive.

Include sounds for:

- Normal piece movement.
- Captures.
- Check notifications.
- Checkmate.
- Castling.
- Pawn promotion.
- Game start.
- Game completion.
- Resignation.
- Clock warnings, where applicable.

### Sound design:

- Find a satisfying, crisp, slightly weighty chess-piece movement sound.
- Captures should have a distinct sound from normal movement.
- Avoid generic arcade-style sound effects.
- Keep the audio sophisticated and consistent with the traditional chess atmosphere.
- Prevent overlapping or excessively loud audio.
- Add an accessible sound toggle and volume controls.

The piece movement sound is particularly important. It should feel satisfying, confident, and impactful without becoming distracting.

Use properly licensed or original audio assets.

---

## 5. Analyze and Massively Improve the Chess AI

Before modifying the AI, thoroughly inspect its current architecture and implementation.

I want substantial improvements to its intelligence, decision-making, responsiveness, and gameplay experience.

### AI analysis:

Identify:

- Weaknesses in its current move selection.
- Inefficient decision-making.
- Repetitive or predictable behavior.
- Poor difficulty scaling.
- Unnecessary delays.
- Problems with move evaluation.
- Opportunities to improve search depth and performance.

### AI improvements:

Implement meaningful improvements to:

- Position evaluation.
- Move selection.
- Tactical awareness.
- Piece safety.
- King safety.
- Material evaluation.
- Positional play.
- Opening decisions.
- Endgame decisions.
- Capture evaluation.
- Check and checkmate awareness.

The AI should make more natural and strategically reasonable decisions.

Avoid simply introducing artificial delays to make the AI appear smarter.

### AI difficulty options:

Expand the existing difficulty selection with additional levels.

For example:

1. Beginner.
2. Easy.
3. Casual.
4. Intermediate.
5. Advanced.
6. Expert.
7. Master.
8. Grandmaster.

Each difficulty should have meaningful differences in playing strength.

Difficulty should be determined by actual AI decision-making capabilities, not just arbitrary response delays.

Ensure:

- Beginner players receive more forgiving opponents.
- Intermediate players face increasingly strategic opponents.
- Advanced players encounter stronger tactical and positional decisions.
- Higher levels use more sophisticated evaluation and search strategies.

Keep AI response times reasonable. Higher difficulties should not freeze the interface or make the game feel unresponsive.

If the existing project uses a chess engine or library, investigate whether it can be improved or configured more effectively before replacing it.

---

## 6. AI Behavior & Gameplay Flow

Improve the way AI opponents interact with the game.

I want the gameplay to feel natural and uninterrupted.

Implement improvements such as:

- Smooth transitions between player and AI turns.
- Clear indication of whose turn it is.
- Appropriate AI response timing.
- No unnecessary waiting between moves.
- Reliable move execution.
- Accurate check and checkmate detection.
- Proper handling of captures and special moves.
- No duplicate AI moves.
- No AI moves occurring during the wrong turn.
- No interruptions caused by animations or asynchronous operations.

The AI should feel like an actual chess opponent rather than a script that randomly selects legal moves.

Make sure all AI levels work correctly in both 2D and 3D modes.

---

## 7. Introduce Speed Chess / Timed Chess

Add a dedicated Speed Chess option.

This feature must be available in both 2D and 3D gameplay.

Support:

- Player vs AI.
- Two-player matches.
- Existing 2v2 modes.
- All available AI difficulty levels.

### Time controls:

Introduce standard chess time-control options, such as:

- 1+0: Bullet.
- 2+1: Bullet.
- 3+0: Blitz.
- 3+2: Blitz.
- 5+0: Blitz.
- 5+3: Blitz.
- 10+0: Rapid.
- Custom time control.

The notation represents starting time in minutes plus increment in seconds.

### Clock functionality:

- Display each player's remaining time clearly.
- Start the appropriate clock when the match begins.
- Switch clocks automatically after legal moves.
- Apply increments correctly.
- Pause clocks when the game is paused, if pausing is supported.
- Detect time expiration reliably.
- Handle timeout outcomes correctly.
- Prevent clocks from continuing after the match ends.

For 2v2, ensure the existing team structure and turn order are respected.

Make the clocks visually consistent with the new chess interface.

**Important:** Speed Chess must be a genuine gameplay mode, not simply a visual timer added to an otherwise unchanged match.

---

## 8. Improve Existing 2D and 3D Modes

Preserve both existing board modes while improving their presentation.

### 2D:

- Improve piece artwork.
- Refine board appearance.
- Improve move animations.
- Improve selected-piece indicators.
- Improve legal-move highlighting.
- Improve last-move highlighting.
- Improve check and checkmate indicators.
- Maintain excellent readability.

### 3D:

- Improve piece models.
- Improve lighting and materials.
- Refine camera movement.
- Improve animations.
- Improve board depth and perspective.
- Maintain responsive interaction.

Both modes must support:

- All AI difficulties.
- Speed Chess.
- Existing multiplayer functionality.
- Existing gameplay features.
- Sound effects.
- Match controls.

Switching between 2D and 3D should not break the current game state or require unnecessary resets unless technically necessary.

---

## 9. Codebase Organization & File Separation

The existing `index.html` contains code that needs to be organized into separate files.

Carefully restructure the project into a clean, maintainable architecture.

For example:

```text
Board-Games/
│
├── index.html
│
├── css/
│   ├── styles.css
│   ├── chessboard.css
│   ├── chess-pieces.css
│   ├── 3d-chess.css
│   ├── animations.css
│   └── responsive.css
│
├── js/
│   ├── script.js
│   ├── game-engine.js
│   ├── chess-ai.js
│   ├── chessboard.js
│   ├── chess-3d.js
│   ├── sound-manager.js
│   ├── timer.js
│   ├── game-settings.js
│   └── ui-manager.js
│
└── assets/
    ├── pieces/
    ├── sounds/
    ├── textures/
    └── models/
```

This is a suggested structure. Adapt it to the existing project rather than forcing unnecessary files or dependencies.

### Important restructuring requirements:

- Move CSS into appropriate stylesheet files.
- Move JavaScript into appropriate script files.
- Preserve existing functionality and dependencies.
- Maintain correct script loading order.
- Preserve all existing event listeners and initialization logic.
- Update asset paths correctly.
- Avoid duplicate declarations and conflicting styles.
- Ensure all scripts and stylesheets load correctly.
- Avoid introducing unnecessary external dependencies.

Do not delete or overwrite working functionality simply to make the architecture cleaner.

---

## 10. Performance, Stability & Compatibility

The upgraded game must remain reliable.

Test the following:

- Starting a new match.
- Player vs AI.
- Two-player matches.
- Existing 2v2 gameplay.
- Every AI difficulty.
- 2D gameplay.
- 3D gameplay.
- Speed Chess.
- Clock switching and increments.
- Captures and special chess moves.
- Check and checkmate.
- Resignation.
- Game completion.
- Restarting matches.
- Switching between supported settings.
- Sound toggles.
- Responsive layouts.

Also check:

- Browser console errors.
- Missing assets.
- Broken imports.
- Incorrect file paths.
- Memory leaks.
- Animation performance.
- AI processing delays.
- Timer synchronization.
- UI responsiveness.

Preserve existing game rules and use reliable legal-move validation. Do not introduce situations where illegal moves can be played.

---

## 11. Overall Visual Direction

The entire redesign should follow one consistent design philosophy.

I want:

- Premium chess aesthetics.
- Sophisticated board materials.
- Detailed chess pieces.
- Balanced lighting.
- Smooth transitions.
- Subtle animations.
- Clean typography.
- Refined menus.
- Immersive full-screen gameplay.
- Clear visual hierarchy.
- Consistent 2D and 3D experiences.

Avoid:

- Excessive neon effects.
- Overly bright backgrounds.
- Distracting animations.
- Unnecessary UI elements.
- Oversized controls.
- Excessive visual clutter.
- Generic arcade aesthetics.
- Design choices that compromise chessboard visibility.

The final result should feel like a professionally developed chess application.

---

## 12. Development Instructions & Implementation Order

Follow this sequence carefully:

**Phase 1 — Inspect**

- Analyze all existing project files.
- Understand the current architecture.
- Identify existing features and dependencies.
- Inspect the current chess AI.
- Identify potential compatibility issues.

**Phase 2 — Restructure**

- Separate HTML, CSS, and JavaScript.
- Organize supporting assets.
- Verify that the existing game still works after restructuring.

**Phase 3 — Redesign**

- Upgrade the chessboard.
- Redesign the chess pieces.
- Improve 2D and 3D presentation.
- Upgrade lighting and animations.
- Implement the full-screen match experience.

**Phase 4 — Gameplay Improvements**

- Improve the AI.
- Add difficulty options.
- Improve AI responsiveness.
- Implement Speed Chess.
- Integrate time controls across supported game modes.

**Phase 5 — Audio**

- Add sound effects.
- Implement sound controls.
- Verify that audio works correctly across gameplay events.

**Phase 6 — Testing**

- Test every existing and newly introduced feature.
- Resolve compatibility issues.
- Fix visual and functional bugs.
- Verify that no existing functionality has been lost.

**Phase 7 — Final Review**

- Review the entire implementation.
- Remove unnecessary code.
- Improve performance.
- Verify the final file structure.
- Ensure the project is ready to run.

### CRITICAL DEVELOPMENT RULES

1. Preserve all existing features unless a specific improvement requires changing their implementation.
2. Do not replace working systems with incomplete placeholders.
3. Do not leave buttons that look functional but do nothing.
4. Do not implement visual-only AI improvements.
5. Do not sacrifice gameplay functionality for visual design.
6. Do not break existing 2v2 or multiplayer functionality.
7. Do not introduce unnecessary dependencies.
8. Make changes directly to the existing project files.
9. Test the implementation instead of assuming that the code works.
10. If a feature cannot be completed because of an existing technical limitation, explain the limitation rather than pretending it works.

---

## 13. Final Deliverables & Additional Ideas

Once the entire upgrade has been implemented and tested:

Provide a concise development summary containing:

- Major UI improvements.
- Chess piece and board upgrades.
- 3D rendering improvements.
- AI improvements.
- New difficulty levels.
- Speed Chess functionality.
- Audio additions.
- Codebase restructuring.
- Features preserved.
- Tests performed.
- Any remaining issues.

Finally, provide a separate section titled:

**Future Improvements & Feature Ideas**

Suggest additional features, gameplay mechanics, designs, and improvements that could make Board-Games even better.

Prioritize ideas that would genuinely improve the chess experience, such as:

- Chess puzzles and daily challenges.
- Opening explorer.
- Match history and statistics.
- AI personality variations.
- Online ranked matchmaking.
- Player profiles and progression.
- ELO rating system.
- Spectator mode.
- Replay and move analysis.
- Custom chessboards and piece themes.
- Achievements and rewards.
- Tournament mode.
- Chess lessons and tutorials.

Do not implement these additional suggestions unless they are already part of the existing functionality or explicitly requested. Present them as future development ideas.

**FINAL OBJECTIVE:** Transform Board-Games into a polished, immersive, full-screen chess application with significantly improved AI, premium 2D and 3D visuals, satisfying sound effects, and properly integrated Speed Chess functionality—all without losing the features that already work.
