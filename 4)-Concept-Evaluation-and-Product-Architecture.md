## Task 1 - Assign weights to the objectives

| Objectives | Weights |
| :--- | :---: |
| Battery monitoring | 8 |
| Portable | 5 |
| Efficiency | 7 |
| Safety and | 6 |
| cost | 6 |

## Task 2 : Write Pugh chart for the 4 alternative designs shown in figures

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| battery monitoring | 8 | 0 | 0 | datum | - |
| Portable | 5 | 0 | ++ | datum | + |
| Efficiency | 7 | + | + | datum | - |
| Safety and Stability | 6 | ++ | - | datum | -- |
| cost | 6 | + | -- | datum | + |
| Score(+) | | 25 | 7 | 0 | 11 |
| Score (-) | | 5 | 18 | 0 | 27 |
| Total | **23** | **20** | **-11** | **0** | **-16** |

## Task 3 : Justification for the scores given

| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | battery monitoring | 0 | - Essential for embedded/robotic systems where power stability directly affects performance. |
| **1** | portable | ++ | The design is relatively portable, but factors like chassis size or lead-acid battery weight reduce full portability compared to lighter |
| **1** | efficiency | + | Efficient energy use and parallel processing improve system responsiveness and reduce wasted power. |
| **1** | safety | - | Safety features are present but lead-acid batteries pose risks like leakage or overcharging, so not the highest rating. |
| **1** | cost | -- | Hardware components inherently add cost, so this gets the lowest score. |
| **2** | battery monitoring | 0 | No dedicated monitoring system included |
| **2** | portable | ++ | Lightweight Li-Po battery and compact ESP32 improve portability. |
| **2** | efficiency | + | ESP32 and Li-Po battery enhance efficiency but mechanism adds losses. |
| **2** | safety | - | Li-Po battery poses overheating and handling risks. |
| **2** | cost | -- | Advanced sensors and mechanisms make the design expensive. |
| **3** | battery monitoring | datum | used as a reference |
| **3** | portable | datum | used as a reference |
| **3** | efficiency | datum | used as a reference |
| **3** | safety | datum | used as a reference |
| **3** | cost | datum | used as a reference |
| **4** | battery monitoring | - | No dedicated monitoring system reduces reliability. |
| **4** | portable | + | Li-Po battery and compact sensors improve portability, but tracked mechanism adds bulk. |
| **4** | efficiency | - | Raspberry Pi consumes more power and tracked mechanism lowers energy efficiency. |
| **4** | safety | -- | - Li-Po battery risks plus tracked mechanism hazards outweigh protection circuit benefits. |
| **4** | cost | + | Components are moderately priced, with Li-Po and sensors balancing Raspberry Pi's higher cost. |