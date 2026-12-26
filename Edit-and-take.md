# Edit and take

The lock button at the top right of the page has three states.

| Button | A press in the grid |
|---|---|
| **LOCKED** | Only looks. Opens what you pressed. |
| **EDIT** | Is planned. Nothing changes yet. |
| **DIRECT** | Switches at once. |

![A plan of two edits, TAKE 2 at the top right](images/edit-and-take.png)

Every page opens LOCKED, desktop and phone.

## Plan, then take

1. Press LOCKED. It reads EDIT.
2. Press squares in the grid. A half square will come on. A crossed square will go off. The list says what waits: "Nothing changes until TAKE."
3. Press a planned square again to drop it. CANCEL drops all and locks.
4. Press **TAKE n**. All n edits are carried out at once, and the page locks again. Ctrl+Enter (Cmd+Return on a Mac) does the same.

Each computer is asked at once, but they do not change in the same instant. On one computer with six outputs on three engines, the first and last change were 23 to 56 ms apart in the middle and 198 ms at most. Across a network it is longer.

The list also says what a take does that you did not plan. "Also starts: Out 2" means a stopped stream will start whole.

When you pick a send's input on a device's page in EDIT, the page asks first ("Changes the sound now": Change or Cancel). In DIRECT it changes at once.

## If something changed while you planned

Somebody else may change a route before you press TAKE. The page marks that edit with a red cross, and does not take it. A press that was already done by somebody else says "already done elsewhere": "Console Out 1 changed since". The same for a send that was renamed or made anew, and for another device now at the same address. Press the square again to plan it from what plays now.

If a take only partly worked, the page says "3 of 4 taken", opens the list, and says which part failed, why, and what plays there now. **Plan 1 again** plans those anew.

![3 of 4 taken: one not taken, the device did not answer](images/take-part-not-taken.png)

What was not taken is not carried out later: a device that was out of reach is asked first whether it answers, and if it does not within 1.5 seconds nothing is sent, and the page says so.

## Direct

Hold the lock button for 0.6 seconds. It blinks slowly. Each press now acts at once, as in earlier versions.

DIRECT ends by itself after 5 minutes without a press, and when the computer or phone wakes from sleep. EDIT with nothing planned ends the same way. Holding the button is refused while edits wait: the page says "TAKE or CANCEL first".

## On a phone

The grid's header shrinks to a short one while you scroll. Press a name or number to see the whole name in the line under the tabs.
