# Matchtoria

A match-3 puzzle game made in Unity, built by two people as a Dream Games case-study project.
Swap tiles to make matches, clear boxes, vases and stones with rockets, TNT and color bombs, and finish the goals before
your moves run out.

> [!WARNING]
> **This is a prototype** with filler assets, not a finished game. For example, swapping two special tiles together is not finished yet.
>
> The art shown in the clip belongs to Dream Games. Its asset files are **not in this repository** or its commit history;
> a fresh checkout uses simple filler art instead.

<p align="center">
  <img src="docs/media/match3-demo.gif" width="280" alt="A Matchtoria level in play">
</p>

| | |
|---|---|
| **Engine** | Unity 6000.6.4f1 |
| **Start scene** | `Assets/Scenes/Bootstrap` |
| **Levels** | 10, in `Assets/Resources/Levels` |
| **Libraries** | DOTween, Newtonsoft JSON, Input System, uGUI (TextMesh Pro), URP |
| **Screen** | 9:16 portrait (Game view e.g. 1080x1920) |

## Under the hood

- **Architecture:** the rules for swaps, matches and falls run in plain C# classes such as [`BoardModel`](Assets/Scripts/Models/BoardModel.cs), not in MonoBehaviours. They produce timestamped commands, and [`BoardView`](Assets/Scripts/Views/BoardView.cs) plays them back with DOTween.
- **Tests:** 100+ NUnit test cases in [`Tests/PureLogic`](Tests/PureLogic) cover swaps, matches, falls, damage and pooling.

## How to play

1. Open the project with Unity 6000.6.4f1. Placeholder art is created on the first import.
2. Open `Bootstrap` and press Play. The button shows the current level; click it.
3. Click two adjacent tiles, one after the other, to swap them.
4. Clear the goals before the moves run out.

To start again from level 1, use **Tools > Reset Player Data**.
