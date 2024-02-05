1. User Roles:

Player (U1):
U1.1: Players register and log in using traditional usernames and passwords provided by the GameMaster.
U1.2: No restrictions on the number of tests a player can take.

GameMaster (U2):
U2.1: GameMaster creates and manages tests through a web-based form.
U2.2: GameMaster adds/edit players to a database, marks players as active, and manually selects active players for a test.
U2.3: GameMaster can edit or remove questions from a test and is visibly notified if players have already started the test.

2. Functionality:

Authentication (F1):
F1.1: Players register and log in using traditional username and password.

Test Management (F2):
F2.1: Test-related data stored in MySQL.

F2.2: GameMaster can reuse questions across multiple tests.

Player Experience (F3):
F3.1: Players cannot retake tests; the system indicates if a player has already taken a specific test.

Results (F4):
F4.1: Player result format to be determined later.
F4.2: GameMaster receives updates on player progress only when logging in.

3. Technical Considerations (T1):
T1.1: Development using React.
T1.2: Basic security measures, including preventing direct URL navigation and ensuring login requirements. Players should never access the database directly.

4. Design and Interface (D1):
D1.1: No specific design preferences or guidelines provided.
D1.2: Mobile-friendly design principles include responsive design, touch-friendly elements, optimized navigation, performance optimization, and cross-browser compatibility.

5. Communication (C1):
C1.1: Asynchronous communication is acceptable.
C1.1.1: Tests are time-limited, and the server time and date are used.
C1.1.2: The server tracks the time when a test is started, and the test ends accordingly.
C1.1.3: Individual question submissions to allow users to resume from where they left off in case of network problems.