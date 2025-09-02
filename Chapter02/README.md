# Chapter 2 — Finite State Machines (FSM) in Unity

This chapter is a hands-on introduction to building AI with Finite State Machines (FSM) in Unity. You'll learn how to model agent behaviors as discrete states (Idle, Patrol, Chase, Attack, etc.), define transitions between them, and implement the logic cleanly in C#.

## Learning objectives
- Understand core FSM concepts: states, transitions, triggers, and guards.
- Implement FSMs in Unity using two common patterns (switch-based and the State Pattern).
- Connect FSM logic to Unity components, animations, and simple sensing.
- Validate behavior in sample scenes and iterate safely.

## Concepts cheat‑sheet
- State: A mode of behavior with its own update logic (e.g., Patrol).
- Transition: A rule to leave one state for another (e.g., player seen → Chase).
- Trigger/Condition: Inputs that cause transitions (distance threshold, timer, event).
- Guard: Extra boolean logic that must be true for a transition to occur.
- State Machine Loop: Enter → Update/Tick → Exit.

## Project structure (where to look)
- `Assets/Scenes/` — Open a scene here to see the AI in action.
- `Assets/Scripts/` — FSM logic and support components.
- `Assets/Resources/` — Config data or prefabs (if provided).
- `Assets/ParticleEffects/` and `Assets/Standard Assets/` — Visuals/utilities used by the scenes.

## Setup
1. Open the `Chapter02` project in Unity.
2. Open a scene under `Assets/Scenes/`.
3. Press Play to observe the baseline AI. If agents don’t move, see Troubleshooting.

Optional (navigation): If a scene uses Unity Navigation, open Window → AI → Navigation and Bake to generate a NavMesh, then ensure agents have a NavMeshAgent component and targets are reachable.

## Implementing an FSM in C#

### A. Lightweight switch‑based FSM
Good for small AIs and prototyping.

```csharp
public enum AgentState { Idle, Patrol, Chase }

public class SimpleFsm : MonoBehaviour {
	public AgentState state = AgentState.Idle;
	public Transform target;
	public float chaseDistance = 8f;

	void Update() {
		switch (state) {
			case AgentState.Idle:
				// Idle logic...
				if (CanSeeTarget()) state = AgentState.Chase;
				break;
			case AgentState.Patrol:
				// Patrol logic...
				if (CanSeeTarget()) state = AgentState.Chase;
				break;
			case AgentState.Chase:
				// Chase logic...
				if (!CanSeeTarget()) state = AgentState.Patrol;
				break;
		}
	}

	bool CanSeeTarget() => target && Vector3.Distance(transform.position, target.position) < chaseDistance;
}
```

Pros: Minimal code, fast iteration. Cons: Can get unwieldy as states grow.

### B. The State Pattern (Enter/Update/Exit)
Scales better and keeps each state self‑contained.

```csharp
public interface IState {
	void Enter();
	void Tick();
	void Exit();
}

public class StateMachine {
	public IState Current { get; private set; }
	public void ChangeState(IState next) { Current?.Exit(); Current = next; Current?.Enter(); }
	public void Tick() => Current?.Tick();
}

public class FsmRunner : MonoBehaviour {
	StateMachine _fsm = new StateMachine();
	void Start() { /* _fsm.ChangeState(new IdleState(this)); */ }
	void Update() { _fsm.Tick(); }
}
```

Each state (e.g., `IdleState`, `PatrolState`) holds only the logic it needs and signals transitions by calling `ChangeState(...)` when conditions are met.

## Wiring in Unity
- Attach your FSM MonoBehaviour to the agent GameObject.
- Expose references (targets, waypoints, sensors) via public fields/SerializeField.
- Use Gizmos in `OnDrawGizmosSelected()` to visualize ranges and paths while debugging.
- If using animations, map state changes to Animator parameters or use Animation Events.

## Test checklist
- Agent starts in an expected default state.
- Transitions occur only when conditions are true (no flicker/oscillation).
- Edge cases: target missing, out of range, obstacle present.
- Performance: Update work is small; physics queries are batched or rate‑limited.

## Troubleshooting
- Agent doesn’t move: verify a movement component exists (CharacterController, Rigidbody, or NavMeshAgent) and inputs are applied.
- No transitions: are conditions reachable? Log or draw debug lines to confirm sensing.
- NavMesh issues: Bake the NavMesh for the open scene; ensure agent radius/height fit.
- Null references: assign all serialized fields in the Inspector; check prefab overrides.

## Extend your FSM (exercises)
- Add a new state (e.g., Search) that runs for a timed duration before returning to Patrol.
- Introduce health and a Flee state that triggers below a threshold.
- Replace distance checks with a field‑of‑view cone using dot products and raycasts.
- Persist simple config (speeds, ranges) in ScriptableObjects for easy tuning.

## Further reading
- Unity Manual — Navigation: https://docs.unity3d.com/Manual/Navigation.html
- Unity Scripting API — NavMeshAgent: https://docs.unity3d.com/ScriptReference/NavMeshAgent.html
- State Pattern overview (GoF pattern) — Many references online; apply Enter/Update/Exit in Unity.

## Credits
Based on concepts from “Unity Artificial Intelligence Programming (Fourth Edition)”. This README summarizes key ideas and adds practical Unity guidance; it doesn’t reproduce the book’s text.
