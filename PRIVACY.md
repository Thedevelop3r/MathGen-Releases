# MathGen privacy policy

MathGen does not collect personal data, and nothing you do in MathGen is
sent to its publisher.

- It has no accounts, analytics, advertising or crash reporting.
- Your equations, boards and settings stay on your computer: settings are
  saved in your Windows user profile (or next to the program in portable
  mode), and your work only where you save, copy, export or print it.
- Your name and MathGen ID are made and kept on your computer. The ID is
  random; it is not linked to you, your computer or any account.

## Live lessons

MathGen connects to other computers only when you use a Live lesson
(the Live tab):

- A teacher who starts a session shares their MathGen window (what it
  draws, and the mouse pointer) with the students who join with its code.
  Only MathGen is shared, never the rest of the screen.
- A student who joins sends their name and MathGen ID to the teacher's
  MathGen, so the teacher can see who is there and let them in. Answers to
  quick polls, quizzes, raised hands and chat messages go to the teacher too.
  Quiz answers and results stay on the teacher's computer and are never sent
  to a school's Live server. A student can take a copy of the teacher's
  equation and board if the teacher allows it.
- The computers connect to each other directly, encrypted. When a direct
  connection isn't possible, the encrypted traffic passes through a relay
  server (the public relays of the networking library MathGen uses, or a
  school's own relay); the relay can't read it and nothing is stored.
- A teacher can save the session's list of names and IDs as a class file,
  on their own computer.

### Voice and chat (MathGen 5.2)

- **The teacher's microphone** is used only while the teacher has *Mic on*
  in the class panel. What it picks up goes, as it happens, to the
  students in the session. It is not recorded or saved, by MathGen or
  anyone else's MathGen.
- **A student's microphone is never on by itself.** Students are muted
  and can't unmute. MathGen opens a student's microphone only while the
  teacher has let them ask (after they raised their hand), and closes it
  when the teacher presses *Done* or the student lowers their hand.
  Meanwhile the teacher and the other students in the session hear them,
  and Windows shows that the microphone is in use. Nothing is recorded.
- MathGen asks Windows for the microphone only at those times; it can be
  turned off for MathGen in Windows Settings (Privacy and security,
  Microphone), which turns voice off and leaves the rest of Live lessons
  working.
- **Chat messages** go to the teacher's MathGen and from there to the
  students in the session, with the writer's name (never their MathGen
  ID). The teacher can open, pause or turn off the chat and stop a
  student from chatting or raising their hand. The teacher's MathGen keeps
  the session's chat while it runs, and the teacher can save it as a text
  file on their own computer; a student's MathGen keeps the messages only
  while they watch.
- **Blocking**: a student who blocks another hides that student's
  messages on their own computer, for that lesson. Nobody is told.
- Voice and chat travel like the rest of the lesson: directly between the
  computers, encrypted, or through a relay that can't read them.

When the session ends, nothing about it is kept anywhere except what the
teacher or students saved themselves (a class file, a saved chat), or, for
a lesson hosted with a school's Live server link, the attendance that
server keeps (below).

### A school's Live server (MathGen 5.3)

A school can run its own Live server: separate software, installed and
run by the school on its own computer or server, never by MathGen's
publisher. Teachers sign in on its website and reserve a link for a
lesson. MathGen talks to such a server only when a teacher hosts with its
host link or a student joins with its student link; with a code, nothing
changes.

- **The teacher's MathGen** sends the host link's key to the server, and
  its own network address in the lesson, so students can reach it. While
  it hosts, it reports the class to the server every few seconds: the
  students' names and MathGen IDs, who is watching or waiting, raised
  hands, whether the screen is paused and whether the chat is open. This
  is what the teacher's dashboard on the school's website shows. The
  chat's words, voice and what is on the screen are never sent to the
  server.
- **A student's MathGen** sends the student link and its own network
  address in the lesson, so the server can let it reach the teacher. The
  student's name and MathGen ID go to the teacher's MathGen, as in any
  lesson; the server learns them only from the teacher's report.
- **What the server keeps** is up to the school that runs it. As MathGen's
  Live server is made, it keeps the teacher's email address and their
  reserved links, a lesson's attendance (each student's name, MathGen ID
  and when they were first and last seen) for 90 days, and the students'
  network addresses only until the link ends. Sign-in links and website
  sessions are kept only as hashes and deleted when they expire.
- **The lesson itself** still travels encrypted between the computers; the
  server relays it but can't read it.

The school is responsible for its server and for what it keeps; its
teachers and students can ask the school. MathGen's publisher receives
nothing from any school's server.

## The exam edition

The exam edition has no Live lessons and no network code at all; when it
is installed, Windows Firewall blocks it in both directions. It can put
the student's name and ID under exported pictures, if the school chose
that.

## Links and the review card

The links in Help → About open in your web browser, only when you click
them.

After about 30 minutes of use, MathGen asks once whether you would review
it in the Microsoft Store. To know when, it counts how long it has been in
use, in its settings file on your computer; that number is never sent
anywhere. The Store's review page opens only if you choose *Review*, and
what you write there is between you and the Microsoft Store.

Questions: open an issue at https://github.com/Thedevelop3r/MathGen-Releases/issues.

Publisher: Bilal Amjad, https://github.com/Thedevelop3r
