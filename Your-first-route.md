# Your first route

Anyway Route runs on at least one computer ([Getting started](Getting-started)). Now hear something through it.

## 1. Have something to listen to

Any one of these:

- **A Dante device** with AES67 mode on, restarted, and an AES67 multicast flow made. The steps: [Dante devices](https://github.com/Anyway-Audio/anyway-stream/wiki/Dante-and-other-AES67-devices#dante-devices).
- **Another computer with Anyway Route and its sound card.** It sends what programs play to that card, as a stream named after the computer. See [The sound card](The-sound-card).
- **Any other AES67 device** that announces its streams.

A microphone is never sent unless you make a send for it yourself.

## 2. Open the routing page

On any phone, tablet or computer on the same network, open the address your install printed:

```
http://192.0.2.10:8080/
```

You see a grid. **Send** is down the side: every device that sends, one row a channel. **Receive** is along the top: every Anyway Route computer, one column an output.

A stream can take up to a minute to appear.

## 3. Click where they meet

Press the lock button at the top right: it reads **EDIT**. (Every page starts LOCKED. [Edit and take](Edit-and-take).)

Press the square where channel 1 of the stream meets output 1 of the computer you want to hear it on. Do the same for channel 2 and output 2. Half squares are planned: nothing plays yet. Press **TAKE 2**.

A solid black square plays. Red means routed but not well: hold the pointer over it to see why.

On a phone there is a list instead of a grid. Pick a channel beside each output.

![The page on a phone](images/phone.png)

## 4. Hear it

Within a second or two it plays.

**On a Mac installed with the package**, the sound goes to the Anyway Card. To hear it on the speakers, route it to Speakers. See [The sound card](The-sound-card#mac).

Now try to break it:

- **Restart** the computer. It plays again by itself, with no page open.
- **Unplug** the sender for a few seconds. The route comes back.
- **Click the square again** to remove the route.

Nothing heard? [Troubleshooting](Troubleshooting). More about the page: [Use the routing page](Use-the-routing-page).
