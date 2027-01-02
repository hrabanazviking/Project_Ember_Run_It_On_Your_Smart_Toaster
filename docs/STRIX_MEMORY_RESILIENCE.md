# Strix memory resilience: Project_Ember_Run_It_On_Your_Smart_Toaster

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README.md](https://github.com/hrabanazviking/Project_Ember_Run_It_On_Your_Smart_Toaster/blob/1aea5c624f9172ad32811aa35d748742ed2a4396/README.md) at `1aea5c624f9172ad32811aa35d748742ed2a4396`.

Extend ember.yaml capability profile with explicit local backend, model/context hard caps, turn reservation and cold-start behavior; read actual runtime envelope rather than choosing a huge context on Strix from physical RAM alone. Defer background Well synchronization during local prefill. Verify the same saved turn survives admission rejection and that low-memory profiles do not silently choose a remote provider.
