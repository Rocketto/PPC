# PPC: predator–prey ecosystem simulation

A real-time ecosystem simulation built on Python's process and inter-process communication primitives: grass grows, prey eat it, predators hunt the prey, and a live dashboard shows the three populations.

It was written for the *Programmation Parallèle et Concurrente* course at INSA Lyon. The project report (in French) is in [`RAPPORT_PPC.pdf`](RAPPORT_PPC.pdf).

## Architecture

Every animal is its own **operating-system process**. They share one world through several IPC mechanisms:

| Need | Mechanism |
|---|---|
| Shared world state (grass, populations, drought) | A `multiprocessing.managers.BaseManager` server exposing one `Ecosysteme` object; every access is guarded by a mutex |
| Animals announce themselves | A TCP socket server where each prey/predator sends its PID |
| Live populations to the dashboard | A `multiprocessing.Queue` feeding a separate display process (matplotlib) |
| Dashboard controls to the simulation | Unix signals: `SIGUSR1` triggers a drought, `SIGUSR2` adds a prey, `SIGHUP` adds a predator |
| The world's clock and grass growth | Two background threads in the environment process |

Rules of the world:

- Grass grows by 3 per tick up to 60 (initial value 30).
- Each animal starts with 30 energy and loses 1 per second.
- A predator below its hunger threshold atomically picks an edible prey from the shared list, kills it with `SIGTERM` and gains 20 energy. Picking is atomic so two predators cannot eat the same prey.
- A drought sets the grass back to zero for five time units.

Defaults: 10 prey, 3 predators (see `parameters` in `environment.py`).

## Run it

```bash
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
python3 environment.py
```

The dashboard shows each population as a curve with its current value, and has buttons to trigger a five-unit drought, add a prey or add a predator.

## Notes

- Ports are fixed on `localhost` (`50010` for TCP, `50020` for the manager).
- `environment.py` locates `prey.py` and `predator.py` through a path ending in `PPC/`, so run the project from a folder named `PPC`.
- Signals are Unix-only: this runs on Linux and macOS, not Windows.
