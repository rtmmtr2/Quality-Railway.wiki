# Ticket System Tutorial

This tutorial is designed to help players quickly get started with the ticket system in this mod. It was jointly compiled by the Quality Rails Mod development team.

This tutorial is licensed under the CC BY-NC license.

---

## Tickets

1. **Red Ticket**: Purchased from the Ticket Machine Block, cannot be crafted.
<img width="64" height="64" alt="red_ticket" src="https://github.com/user-attachments/assets/8502e78f-9e4d-42e9-a13c-d53d3f651402" />

2. **Blue Ticket**: Purchased from the Ticket Machine Block, cannot be crafted.
<img width="64" height="64" alt="blue_ticket" src="https://github.com/user-attachments/assets/113b0334-902a-42a7-91c9-b71e6aa5485b" />

---

## Ticket Machine Block

Generally, when a player right-clicks the Ticket Machine Block:

* If the player has three or more emeralds in their inventory, there is a 50% chance to receive either a Red Ticket or a Blue Ticket randomly.
* Otherwise, the message "Purchase a ticket requires at least 3 emeralds" is displayed.

![2025-12-13_18 32 36](https://github.com/user-attachments/assets/fa0bc373-9763-44e4-b950-159e52418abf)
![2025-12-13_18 30 58](https://github.com/user-attachments/assets/04cdc2e5-65e5-4b13-b173-31db93c1dbc6)


---

## Arrive Gate Block Right

Generally, the Arrive Gate Block Right follows this logic:

1. When there is a redstone signal nearby **and** a player right-clicks the block while holding any ticket, the gate "opens" and its indicator light turns from gray to green.
2. When the nearby redstone signal is removed, the gate "closes" and its indicator light turns from green to gray.

Therefore, pressure plates are typically placed in front of the gate for use.

![2025-12-13_18 46 50](https://github.com/user-attachments/assets/e2297492-9498-47e7-a5fd-b8ffdbbb53e1)
![2025-12-13_18 45 10](https://github.com/user-attachments/assets/eddab801-3ec8-4f93-98a6-39ecc4747d07)


---

## Depart Gate Block Right

Generally, the Depart Gate Block Right operates with the same logic as the Arrive Gate Block Right, but it **consumes one ticket from the player's inventory** when it "opens".

---

## Gate Block Left

Used to form a complete gate passage. Purely decorative.

---

## Special Usage

You can also make a gate stay permanently open by using a Debug Stick (`minecraft:debug_stick`) to set the gate's `open` property to `true`.

![2025-12-13_18 56 06](https://github.com/user-attachments/assets/4464c163-f6f5-4c20-9338-ed7c9584e37d)