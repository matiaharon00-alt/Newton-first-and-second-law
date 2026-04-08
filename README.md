# Newton's Second Law — F = ma

An interactive Python/Pygame simulation for exploring Newton's Second Law. Add multiple force vectors to an object, visualise them as arrows, and see the resulting net force and acceleration computed in real time.

![Matimatix](../matimatix.png)

---

## Run

```bash
pip install -r requirements.txt
python main.py
```

---

## What It Simulates

You define a **physical object** (name + mass) and add any number of **force vectors** (magnitude + direction). The simulation:

- Draws each force as a scaled arrow from the object's centre
- Draws the net force vector (vector sum)
- Computes and displays net acceleration **a = F_net / m**
- Animates the object moving under the net force (can be reset)

---

## Physics

| Quantity | Formula |
|---|---|
| Net force components | Fₓ = Σ Fᵢ cos θᵢ,  Fᵧ = Σ Fᵢ sin θᵢ |
| Net force magnitude | F_net = √(Fₓ² + Fᵧ²) |
| Acceleration | a = F_net / m (m/s²) |
| Direction | θ = atan2(Fᵧ, Fₓ) |

---

## Controls

| Key | Action |
|---|---|
| `Space` | Play / Pause animation |
| `R` | Reset object position |
| `F11` | Toggle fullscreen |
| `Esc` | Quit |

---

## Panel Controls

| Control | Effect |
|---|---|
| Object name / mass | Set the object being acted upon |
| Add Force | Add a new force vector (name, magnitude, angle) |
| Force list | Edit or remove individual forces |
| Clear All | Remove all forces |

---

## HUD Readout

| Label | Meaning |
|---|---|
| F_net | Net force magnitude (N) |
| θ | Direction of net force (degrees) |
| a | Net acceleration (m/s²) |
| Each Fᵢ arrow | Individual force vector, scaled to magnitude |

---

## Requirements

- Python 3.9+
- pygame-ce
- pygame_gui
