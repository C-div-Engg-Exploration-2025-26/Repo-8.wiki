2D sketches of the model

<img width="655" height="566" alt="image" src="https://github.com/user-attachments/assets/cb618956-337f-44f8-9b13-7c32e78815ec" />

<img width="650" height="562" alt="image" src="https://github.com/user-attachments/assets/3bad3720-422f-4094-86cd-0aeea39d4f77" />

<img width="655" height="577" alt="image" src="https://github.com/user-attachments/assets/b8feb837-ff00-4585-8613-7c2803810212" />

<img width="652" height="573" alt="image" src="https://github.com/user-attachments/assets/10544473-0bae-4339-b37c-0695ca841f2f" />

3D parts of the model

<img width="750" height="443" alt="image" src="https://github.com/user-attachments/assets/0513476a-693c-4804-9f0a-84427fcb2d49" />

<img width="640" height="526" alt="image" src="https://github.com/user-attachments/assets/de6a86d2-5472-44d7-8afe-9c1bda1be6e6" />

<img width="447" height="343" alt="image" src="https://github.com/user-attachments/assets/457a88d7-33f7-48bd-97d5-8ffcdf21b289" />

<img width="576" height="413" alt="image" src="https://github.com/user-attachments/assets/0908c99a-4034-42e0-b1cd-4a10b0f27880" />

<img width="421" height="480" alt="image" src="https://github.com/user-attachments/assets/00392f67-e3cd-466f-9694-4e76ae84e7e6" />

<img width="421" height="480" alt="image" src="https://github.com/user-attachments/assets/0039bdcc-2b69-4899-bc30-352b3ea1b3da" />

Assembly 

<img width="617" height="500" alt="image" src="https://github.com/user-attachments/assets/f7507d28-ddc0-4376-a1b0-7fcc91f5da43" />
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/5db18083-6bcb-485b-ad93-ab784eee8e70" />

## Flow chart

# Robot Stair-Climbing Flowchart

* **START**
  └── Initialize system
        └── Move Forward <────────────────────────────────────────┐
              │                                                   │
              ├──> [Decision] **Obstacle Detected?** │
              │       ├── **yes** ──> Stop motors /               │
              │       │               Wait/Change direction ──────┘
              │       └── **no**
              │            │
              └──> [Decision] **Step detected?**
                      ├── **no** ─────────────────────────────────┐
                      │                                           │
                      └── **yes** │
                           │                                      │
                           └── Stop and align robot with step <───┘
                                 │
                                 └── Activate climbing mechanism
                                       │
                                       └── Lift front wheels using linkage mechanism <────┐
                                             │                                            │
                                             └──> [Decision] **Front wheel on step?** │
                                                     ├── **no** ──> Continue lifting ─────┘
                                                     │              front wheels
                                                     └── **yes**
                                                          │
                                                          └── Pull body upward
                                                                │
                                                                └── Rear wheels push robot upward
                                                                      │
                                                                      └──> [Decision] **Is Robot balanced?**
                                                                              ├── **no** ──> Adjust position using
                                                                              │              motor control ──┐
                                                                              └── **yes** <──────────────────┘
                                                                                   │
                                                                                   └──> [Decision] **Step fully climbed?**
                                                                                           ├── **no** ──> Continue climbing process ──┐
                                                                                           │                                          │
                                                                                           └── **yes** <──────────────────────────────┘
                                                                                                │
                                                                                                └── Resume Normal Movement
                                                                                                      │
                                                                                                      └──> [Decision] **Battery Low?**
                                                                                                              ├── **no** ──> (Loops back to Move Forward)
                                                                                                              └── **yes** ──> Stop system alert user
                                                                                                                                    │
                                                                                                                                    └── **END**
## circuit diagram

<img width="1173" height="407" alt="image" src="https://github.com/user-attachments/assets/78bb7243-f693-41f0-bbe5-c87022fe793e" />

