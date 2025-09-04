<MADE BY ANMOL SINGH>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Physics Quest - Learn Physics Through Fun</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

        body {
            font-family: 'Poppins', sans-serif;
            position: relative;
        }
        
        /* Watermark */
        .watermark {
            position: fixed;
            bottom: 10px;
            right: 10px;
            color: rgba(0, 0, 0, 0.1);
            font-size: 14px;
            font-weight: 600;
            user-select: none;
            pointer-events: none;
            z-index: 1000;
            text-align: right;
            line-height: 1.2;
        }

        .fade-in {
            animation: fadeIn 0.5s ease-out forwards;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
        }

        .progress-bar {
            transition: width 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }
        
        .option {
            transition: background-color 0.3s ease, border-color 0.3s ease;
            cursor: pointer;
        }
        
        .option:hover {
            background-color: #eef2ff;
        }
        
        .option.correct {
            background-color: #d1fae5;
            border-color: #34d399;
        }
        
        .option.incorrect {
            background-color: #fee2e2;
            border-color: #f87171;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen font-sans flex flex-col">
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex flex-col md:flex-row justify-between items-center">
            <h1 class="text-2xl font-bold text-indigo-700 mb-2 md:mb-0">Physics Quest</h1>
            <div class="space-x-2 md:space-x-4 flex justify-center flex-wrap">
                <button id="homeBtn" class="text-indigo-600 hover:text-indigo-800 font-medium py-1 px-2">Home</button>
                <button id="mcqBtn" class="text-indigo-600 hover:text-indigo-800 font-medium py-1 px-2">MCQs</button>
                <button id="puzzleBtn" class="text-indigo-600 hover:text-indigo-800 font-medium py-1 px-2">Puzzles</button>
                <button id="leaderboardBtn" class="text-indigo-600 hover:text-indigo-800 font-medium py-1 px-2">Leaderboard</button>
            </div>
        </div>
    </nav>

    <main class="container mx-auto px-4 py-8 flex-grow">
        <section id="homepage" class="fade-in text-center">
            <div class="max-w-3xl mx-auto">
                <h2 class="text-4xl md:text-5xl font-bold text-indigo-800 mb-6">Physics Quest – Learn Physics Through Fun</h2>
                <p class="text-lg text-gray-700 mb-10">Master physics concepts by solving engaging multiple-choice questions and interactive puzzles. Track your progress and compete with others on the leaderboard! 🧠🚀</p>
                
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                    <div class="bg-white rounded-xl shadow-lg p-6 card-hover">
                        <div class="text-4xl text-indigo-600 mb-4"><i class="fas fa-question-circle"></i></div>
                        <h3 class="text-xl font-semibold mb-3">MCQ Challenges</h3>
                        <p class="text-gray-600 mb-4">Test your knowledge with curated multiple-choice questions on various physics topics.</p>
                        <button id="startMcq" class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition transform hover:scale-105">Start MCQs</button>
                    </div>
                    
                    <div class="bg-white rounded-xl shadow-lg p-6 card-hover">
                        <div class="text-4xl text-indigo-600 mb-4"><i class="fas fa-puzzle-piece"></i></div>
                        <h3 class="text-xl font-semibold mb-3">Physics Puzzles</h3>
                        <p class="text-gray-600 mb-4">Solve interactive puzzles to reinforce your understanding of physics concepts.</p>
                        <button id="playPuzzles" class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition transform hover:scale-105">Play Puzzles</button>
                    </div>
                    
                    <div class="bg-white rounded-xl shadow-lg p-6 card-hover">
                        <div class="text-4xl text-indigo-600 mb-4"><i class="fas fa-trophy"></i></div>
                        <h3 class="text-xl font-semibold mb-3">Leaderboard</h3>
                        <p class="text-gray-600 mb-4">See how you rank against other physics enthusiasts and track your progress.</p>
                        <button id="viewLeaderboard" class="bg-indigo-600 text-white px-6 py-2 rounded-lg hover:bg-indigo-700 transition transform hover:scale-105">View Leaderboard</button>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-lg p-6 max-w-2xl mx-auto">
                    <h3 class="text-2xl font-semibold text-indigo-700 mb-4">How it Works</h3>
                    <ol class="text-left list-decimal pl-6 space-y-2 text-gray-700">
                        <li>Select either MCQs or Puzzles to start learning.</li>
                        <li>Earn points for correct answers and quick solutions.</li>
                        <li>Check the leaderboard to see your ranking.</li>
                        <li>Improve your score by practicing regularly.</li>
                    </ol>
                </div>
            </div>
        </section>

        <section id="mcqSection" class="hidden fade-in">
            <div class="max-w-2xl mx-auto bg-white rounded-xl shadow-lg p-6">
                <div class="flex flex-col sm:flex-row justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold text-indigo-800 mb-2 sm:mb-0">Physics MCQ Challenge</h2>
                    <div class="bg-indigo-100 text-indigo-800 px-4 py-1 rounded-full font-semibold">
                        Score: <span id="score">0</span>
                    </div>
                </div>
                
                <div class="mb-6">
                    <div class="w-full bg-gray-200 rounded-full h-2.5">
                        <div id="progressBar" class="progress-bar bg-indigo-600 h-2.5 rounded-full" style="width: 0%"></div>
                    </div>
                    <div class="text-sm text-gray-600 mt-1 text-right">
                        Question <span id="currentQuestion">1</span> of <span id="totalQuestions">100</span>
                    </div>
                </div>
                
                <div id="questionContainer" class="mb-6">
                    <h3 id="questionText" class="text-xl font-semibold mb-4 text-gray-800"></h3>
                    
                    <div id="optionsContainer" class="space-y-3">
                        </div>
                </div>
                
                <div id="explanationContainer" class="hidden mb-6 p-4 bg-green-50 border border-green-200 rounded-lg animate-pulse">
                    <h4 class="font-semibold text-green-800 mb-2">Explanation:</h4>
                    <p id="explanationText" class="text-green-700"></p>
                </div>
                
                <div class="flex justify-between">
                    <button id="prevQuestion" class="bg-gray-300 text-gray-700 px-5 py-2 rounded-lg hover:bg-gray-400 transition" disabled>Previous</button>
                    <button id="nextQuestion" class="bg-indigo-600 text-white px-5 py-2 rounded-lg hover:bg-indigo-700 transition">Next</button>
                </div>
            </div>
        </section>

        <section id="puzzleSection" class="hidden fade-in">
            <div class="max-w-3xl mx-auto">
                <h2 class="text-2xl font-bold text-indigo-800 text-center mb-8">Physics Puzzles 🧩</h2>
                
                <div id="puzzleContainer" class="grid grid-cols-1 gap-6 mb-8">
                    </div>
            </div>
        </section>

        <section id="leaderboardSection" class="hidden fade-in">
            <div class="max-w-2xl mx-auto">
                <h2 class="text-2xl font-bold text-indigo-800 text-center mb-8">Physics Quest Leaderboard 🏆</h2>
                
                <div class="bg-white rounded-xl shadow-lg p-6 mb-6">
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="text-xl font-semibold text-indigo-700">Top Scores</h3>
                        <div class="flex items-center space-x-2">
                            <span class="text-gray-600 hidden sm:block">Filter by:</span>
                            <select class="border rounded px-3 py-1">
                                <option>All Time</option>
                                <option>This Week</option>
                                <option>Today</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="overflow-x-auto">
                        <table class="w-full">
                            <thead>
                                <tr class="border-b-2">
                                    <th class="text-left py-2">Rank</th>
                                    <th class="text-left py-2">Username</th>
                                    <th class="text-right py-2">Score</th>
                                    <th class="text-right py-2">Date</th>
                                </tr>
                            </thead>
                            <tbody id="leaderboardBody">
                                </tbody>
                        </table>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-lg p-6">
                    <h3 class="text-xl font-semibold text-indigo-700 mb-4">Your Recent Scores</h3>
                    <div id="yourScores" class="space-y-3">
                        </div>
                </div>
            </div>
        </section>
    </main>

    <div class="watermark">
        ANMOL SINGH<br/>
        IG=rajput_anmolsingh3
    </div>

    <footer class="bg-white border-t mt-12 py-6">
        <div class="container mx-auto px-4 text-center text-gray-600">
            <p>© 2023 Physics Quest. Learn physics through fun interactive challenges.</p>
        </div>
    </footer>

    <script>
        // Data for MCQs and Puzzles
        const questions = [{
                question: "What is the SI unit of force?",
                options: ["Newton", "Joule", "Watt", "Pascal"],
                correctIndex: 0,
                explanation: "The newton (N) is the SI unit of force, named after Sir Isaac Newton."
            },
            {
                question: "Which law states that every action has an equal and opposite reaction?",
                options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"],
                correctIndex: 2,
                explanation: "Newton's Third Law of Motion states that for every action, there is an equal and opposite reaction."
            },
            {
                question: "What does the principle of conservation of energy state?",
                options: ["Energy can be created but not destroyed", "Energy can be destroyed but not created", "Energy cannot be created or destroyed, only transformed", "Energy is constant in closed systems only"],
                correctIndex: 2,
                explanation: "The principle of conservation of energy states that energy cannot be created or destroyed, but can only be transformed from one form to another."
            },
            {
                question: "Which of these is a vector quantity?",
                options: ["Mass", "Speed", "Time", "Velocity"],
                correctIndex: 3,
                explanation: "Velocity is a vector quantity because it has both magnitude and direction."
            },
            {
                question: "What is the acceleration due to gravity on Earth?",
                options: ["9.8 m/s²", "8.9 m/s²", "10 m/s²", "7.6 m/s²"],
                correctIndex: 0,
                explanation: "The standard acceleration due to gravity on Earth is approximately 9.8 m/s²."
            },
            {
                question: "What is the SI unit of electric current?",
                options: ["Ampere", "Volt", "Ohm", "Watt"],
                correctIndex: 0,
                explanation: "The ampere (A) is the SI unit of electric current."
            },
            {
                question: "What is the formula for kinetic energy?",
                options: ["E = mc²", "P = IV", "K = 1/2 mv²", "F = ma"],
                correctIndex: 2,
                explanation: "Kinetic energy (K) is the energy of motion and is calculated using the formula K = 1/2 mv²."
            },
            {
                question: "What is the process of a solid turning directly into a gas called?",
                options: ["Melting", "Sublimation", "Vaporization", "Condensation"],
                correctIndex: 1,
                explanation: "Sublimation is the transition of a substance from the solid to the gas state without passing through the liquid state."
            },
            {
                question: "What is the speed of light in a vacuum?",
                options: ["3 x 10⁸ m/s", "3 x 10⁷ m/s", "3 x 10⁶ m/s", "3 x 10⁹ m/s"],
                correctIndex: 0,
                explanation: "The speed of light in a vacuum is approximately 3 x 10⁸ meters per second."
            },
            {
                question: "Who developed the theory of relativity?",
                options: ["Isaac Newton", "Niels Bohr", "Albert Einstein", "Stephen Hawking"],
                correctIndex: 2,
                explanation: "Albert Einstein is credited with developing the theory of relativity."
            },
            {
                question: "What is the SI unit of resistance?",
                options: ["Ohm", "Volt", "Ampere", "Farad"],
                correctIndex: 0,
                explanation: "The ohm (Ω) is the SI unit of electrical resistance."
            },
            {
                question: "Which particle is responsible for carrying a positive charge in an atom?",
                options: ["Electron", "Neutron", "Proton", "Photon"],
                correctIndex: 2,
                explanation: "Protons are subatomic particles with a positive electric charge."
            },
            {
                question: "What is the name of the force that holds the nucleus of an atom together?",
                options: ["Electromagnetic Force", "Weak Nuclear Force", "Strong Nuclear Force", "Gravitational Force"],
                correctIndex: 2,
                explanation: "The strong nuclear force is the fundamental force that binds protons and neutrons together in the nucleus of an atom."
            },
            {
                question: "What is the unit of power?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The watt (W) is the SI unit of power."
            },
            {
                question: "What is the formula for Ohm's Law?",
                options: ["F = ma", "E = mc²", "P = IV", "V = IR"],
                correctIndex: 3,
                explanation: "Ohm's Law states that the voltage across a conductor is directly proportional to the current flowing through it (V = IR)."
            },
            {
                question: "What is the boiling point of water at standard atmospheric pressure?",
                options: ["0°C", "50°C", "100°C", "212°C"],
                correctIndex: 2,
                explanation: "The boiling point of water at standard atmospheric pressure is 100°C or 212°F."
            },
            {
                question: "Which of the following is an example of a scalar quantity?",
                options: ["Force", "Velocity", "Distance", "Acceleration"],
                correctIndex: 2,
                explanation: "Distance is a scalar quantity, as it only has magnitude, while the others are vector quantities."
            },
            {
                question: "What is the SI unit of temperature?",
                options: ["Fahrenheit", "Celsius", "Kelvin", "Rankine"],
                correctIndex: 2,
                explanation: "The kelvin (K) is the base unit of temperature in the International System of Units (SI)."
            },
            {
                question: "Which of these is an insulator?",
                options: ["Copper", "Aluminum", "Rubber", "Silver"],
                correctIndex: 2,
                explanation: "Rubber is a good electrical insulator, meaning it resists the flow of electric current."
            },
            {
                question: "What is the SI unit of energy?",
                options: ["Watt", "Newton", "Joule", "Pascal"],
                correctIndex: 2,
                explanation: "The joule (J) is the SI unit of energy."
            },
            {
                question: "What type of energy is stored in a compressed spring?",
                options: ["Kinetic energy", "Potential energy", "Chemical energy", "Thermal energy"],
                correctIndex: 1,
                explanation: "Potential energy is the stored energy of an object due to its position or configuration."
            },
            {
                question: "Which of these is a non-renewable energy source?",
                options: ["Solar", "Wind", "Fossil Fuels", "Geothermal"],
                correctIndex: 2,
                explanation: "Fossil fuels (coal, oil, natural gas) are non-renewable as they take millions of years to form."
            },
            {
                question: "What is the SI unit of pressure?",
                options: ["Pascal", "Bar", "Atmosphere", "Torr"],
                correctIndex: 0,
                explanation: "The pascal (Pa) is the SI unit of pressure."
            },
            {
                question: "What is the bending of light as it passes from one medium to another called?",
                options: ["Reflection", "Refraction", "Diffraction", "Dispersion"],
                correctIndex: 1,
                explanation: "Refraction is the change in direction of light as it passes from one medium to another."
            },
            {
                question: "Who proposed the laws of planetary motion?",
                options: ["Galileo Galilei", "Johannes Kepler", "Nicolaus Copernicus", "Isaac Newton"],
                correctIndex: 1,
                explanation: "Johannes Kepler formulated the three laws of planetary motion."
            },
            {
                question: "What is the name of the phenomenon where an object's mass increases with its velocity?",
                options: ["Time dilation", "Length contraction", "Relativistic mass", "Gravitational lensing"],
                correctIndex: 2,
                explanation: "Relativistic mass is the concept that the mass of a body increases as its speed approaches the speed of light."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Volt", "Ampere", "Coulomb", "Farad"],
                correctIndex: 2,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "What is the force of attraction between two masses called?",
                options: ["Electromagnetic force", "Gravitational force", "Strong force", "Weak force"],
                correctIndex: 1,
                explanation: "The gravitational force is the attractive force that exists between any two objects with mass."
            },
            {
                question: "What is the SI unit of luminous intensity?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 0,
                explanation: "The candela (cd) is the SI base unit of luminous intensity."
            },
            {
                question: "What is the process of heat transfer through a fluid (liquid or gas) called?",
                options: ["Conduction", "Convection", "Radiation", "Insulation"],
                correctIndex: 1,
                explanation: "Convection is the transfer of heat by the movement of a fluid."
            },
            {
                question: "What is the sound barrier?",
                options: ["The speed of sound", "The speed of light", "The speed of a rocket", "The speed of an airplane"],
                correctIndex: 0,
                explanation: "The sound barrier is the speed of sound, which is about 343 m/s in dry air."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Newton", "Joule", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the law of conservation of momentum?",
                options: ["Momentum is always constant", "Momentum is always conserved in a closed system", "Momentum is always conserved in an open system", "Momentum is not a real concept"],
                correctIndex: 1,
                explanation: "The law of conservation of momentum states that the total momentum of a closed system remains constant."
            },
            {
                question: "What is the SI unit of magnetic field strength?",
                options: ["Tesla", "Volt", "Ampere", "Ohm"],
                correctIndex: 0,
                explanation: "The tesla (T) is the SI unit of magnetic field strength."
            },
            {
                question: "Which of these is a fundamental particle?",
                options: ["Proton", "Neutron", "Electron", "Atom"],
                correctIndex: 2,
                explanation: "An electron is a fundamental particle; protons and neutrons are made of quarks."
            },
            {
                question: "What is the SI unit of work?",
                options: ["Watt", "Joule", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The joule (J) is the SI unit of work."
            },
            {
                question: "What is the process of converting light energy into electrical energy?",
                options: ["Photoelectric effect", "Electrolysis", "Nuclear fission", "Photosynthesis"],
                correctIndex: 0,
                explanation: "The photoelectric effect is the emission of electrons when electromagnetic radiation, such as light, hits a material."
            },
            {
                question: "What is the speed of a sound wave in water compared to air?",
                options: ["Faster", "Slower", "The same", "Depends on temperature"],
                correctIndex: 0,
                explanation: "Sound waves travel faster in water than in air because water is denser and the molecules are closer together."
            },
            {
                question: "Which of these is a type of electromagnetic radiation?",
                options: ["Sound waves", "Radio waves", "Seismic waves", "Shock waves"],
                correctIndex: 1,
                explanation: "Radio waves are a type of electromagnetic radiation, along with light, X-rays, and gamma rays."
            },
            {
                question: "What is the SI unit of volume?",
                options: ["Liter", "Cubic meter", "Gallon", "Fluid ounce"],
                correctIndex: 1,
                explanation: "The cubic meter (m³) is the SI unit of volume."
            },
            {
                question: "What is the principle behind a rocket's propulsion?",
                options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"],
                correctIndex: 2,
                explanation: "A rocket's propulsion is based on Newton's Third Law: for every action (the expulsion of gas), there is an equal and opposite reaction (the rocket's forward motion)."
            },
            {
                question: "What is the term for the total energy of a system?",
                options: ["Kinetic energy", "Potential energy", "Mechanical energy", "Thermal energy"],
                correctIndex: 2,
                explanation: "Mechanical energy is the sum of kinetic energy and potential energy in a system."
            },
            {
                question: "What is the SI unit of capacitance?",
                options: ["Volt", "Farad", "Ohm", "Ampere"],
                correctIndex: 1,
                explanation: "The farad (F) is the SI unit of capacitance."
            },
            {
                question: "What is a circuit with only one path for the current to flow called?",
                options: ["Parallel circuit", "Series circuit", "Complex circuit", "Simple circuit"],
                correctIndex: 1,
                explanation: "A series circuit has only one path for the current to flow through all components."
            },
            {
                question: "What is the speed of sound at sea level and 20°C?",
                options: ["343 m/s", "1484 m/s", "5120 m/s", "299,792,458 m/s"],
                correctIndex: 0,
                explanation: "The speed of sound in dry air at 20°C is approximately 343 m/s."
            },
            {
                question: "What is the term for a material that allows electricity to flow through it easily?",
                options: ["Insulator", "Conductor", "Semiconductor", "Resistor"],
                correctIndex: 1,
                explanation: "A conductor is a material that conducts heat or electricity."
            },
            {
                question: "What is the SI unit of pressure?",
                options: ["Pascal", "Bar", "Atmosphere", "Torr"],
                correctIndex: 0,
                explanation: "The pascal (Pa) is the SI unit of pressure."
            },
            {
                question: "What is the bending of light as it passes from one medium to another called?",
                options: ["Reflection", "Refraction", "Diffraction", "Dispersion"],
                correctIndex: 1,
                explanation: "Refraction is the change in direction of light as it passes from one medium to another."
            },
            {
                question: "Who proposed the laws of planetary motion?",
                options: ["Galileo Galilei", "Johannes Kepler", "Nicolaus Copernicus", "Isaac Newton"],
                correctIndex: 1,
                explanation: "Johannes Kepler formulated the three laws of planetary motion."
            },
            {
                question: "What is the name of the phenomenon where an object's mass increases with its velocity?",
                options: ["Time dilation", "Length contraction", "Relativistic mass", "Gravitational lensing"],
                correctIndex: 2,
                explanation: "Relativistic mass is the concept that the mass of a body increases as its speed approaches the speed of light."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Volt", "Ampere", "Coulomb", "Farad"],
                correctIndex: 2,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "What is the force of attraction between two masses called?",
                options: ["Electromagnetic force", "Gravitational force", "Strong force", "Weak force"],
                correctIndex: 1,
                explanation: "The gravitational force is the attractive force that exists between any two objects with mass."
            },
            {
                question: "What is the SI unit of luminous intensity?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 0,
                explanation: "The candela (cd) is the SI base unit of luminous intensity."
            },
            {
                question: "What is the process of heat transfer through a fluid (liquid or gas) called?",
                options: ["Conduction", "Convection", "Radiation", "Insulation"],
                correctIndex: 1,
                explanation: "Convection is the transfer of heat by the movement of a fluid."
            },
            {
                question: "What is the sound barrier?",
                options: ["The speed of sound", "The speed of light", "The speed of a rocket", "The speed of an airplane"],
                correctIndex: 0,
                explanation: "The sound barrier is the speed of sound, which is about 343 m/s in dry air."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Newton", "Joule", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the law of conservation of momentum?",
                options: ["Momentum is always constant", "Momentum is always conserved in a closed system", "Momentum is always conserved in an open system", "Momentum is not a real concept"],
                correctIndex: 1,
                explanation: "The law of conservation of momentum states that the total momentum of a closed system remains constant."
            },
            {
                question: "What is the SI unit of magnetic field strength?",
                options: ["Tesla", "Volt", "Ampere", "Ohm"],
                correctIndex: 0,
                explanation: "The tesla (T) is the SI unit of magnetic field strength."
            },
            {
                question: "Which of these is a fundamental particle?",
                options: ["Proton", "Neutron", "Electron", "Atom"],
                correctIndex: 2,
                explanation: "An electron is a fundamental particle; protons and neutrons are made of quarks."
            },
            {
                question: "What is the SI unit of work?",
                options: ["Watt", "Joule", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The joule (J) is the SI unit of work."
            },
            {
                question: "What is the process of converting light energy into electrical energy?",
                options: ["Photoelectric effect", "Electrolysis", "Nuclear fission", "Photosynthesis"],
                correctIndex: 0,
                explanation: "The photoelectric effect is the emission of electrons when electromagnetic radiation, such as light, hits a material."
            },
            {
                question: "What is the speed of a sound wave in water compared to air?",
                options: ["Faster", "Slower", "The same", "Depends on temperature"],
                correctIndex: 0,
                explanation: "Sound waves travel faster in water than in air because water is denser and the molecules are closer together."
            },
            {
                question: "Which of these is a type of electromagnetic radiation?",
                options: ["Sound waves", "Radio waves", "Seismic waves", "Shock waves"],
                correctIndex: 1,
                explanation: "Radio waves are a type of electromagnetic radiation, along with light, X-rays, and gamma rays."
            },
            {
                question: "What is the SI unit of volume?",
                options: ["Liter", "Cubic meter", "Gallon", "Fluid ounce"],
                correctIndex: 1,
                explanation: "The cubic meter (m³) is the SI unit of volume."
            },
            {
                question: "What is the principle behind a rocket's propulsion?",
                options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"],
                correctIndex: 2,
                explanation: "A rocket's propulsion is based on Newton's Third Law: for every action (the expulsion of gas), there is an equal and opposite reaction (the rocket's forward motion)."
            },
            {
                question: "What is the term for the total energy of a system?",
                options: ["Kinetic energy", "Potential energy", "Mechanical energy", "Thermal energy"],
                correctIndex: 2,
                explanation: "Mechanical energy is the sum of kinetic energy and potential energy in a system."
            },
            {
                question: "What is the SI unit of capacitance?",
                options: ["Volt", "Farad", "Ohm", "Ampere"],
                correctIndex: 1,
                explanation: "The farad (F) is the SI unit of capacitance."
            },
            {
                question: "What is a circuit with only one path for the current to flow called?",
                options: ["Parallel circuit", "Series circuit", "Complex circuit", "Simple circuit"],
                correctIndex: 1,
                explanation: "A series circuit has only one path for the current to flow through all components."
            },
            {
                question: "What is the speed of sound at sea level and 20°C?",
                options: ["343 m/s", "1484 m/s", "5120 m/s", "299,792,458 m/s"],
                correctIndex: 0,
                explanation: "The speed of sound in dry air at 20°C is approximately 343 m/s."
            },
            {
                question: "What is the term for a material that allows electricity to flow through it easily?",
                options: ["Insulator", "Conductor", "Semiconductor", "Resistor"],
                correctIndex: 1,
                explanation: "A conductor is a material that conducts heat or electricity."
            },
            {
                question: "What is the SI unit of pressure?",
                options: ["Pascal", "Bar", "Atmosphere", "Torr"],
                correctIndex: 0,
                explanation: "The pascal (Pa) is the SI unit of pressure."
            },
            {
                question: "What is the bending of light as it passes from one medium to another called?",
                options: ["Reflection", "Refraction", "Diffraction", "Dispersion"],
                correctIndex: 1,
                explanation: "Refraction is the change in direction of light as it passes from one medium to another."
            },
            {
                question: "Who proposed the laws of planetary motion?",
                options: ["Galileo Galilei", "Johannes Kepler", "Nicolaus Copernicus", "Isaac Newton"],
                correctIndex: 1,
                explanation: "Johannes Kepler formulated the three laws of planetary motion."
            },
            {
                question: "What is the name of the phenomenon where an object's mass increases with its velocity?",
                options: ["Time dilation", "Length contraction", "Relativistic mass", "Gravitational lensing"],
                correctIndex: 2,
                explanation: "Relativistic mass is the concept that the mass of a body increases as its speed approaches the speed of light."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Volt", "Ampere", "Coulomb", "Farad"],
                correctIndex: 2,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "What is the force of attraction between two masses called?",
                options: ["Electromagnetic force", "Gravitational force", "Strong force", "Weak force"],
                correctIndex: 1,
                explanation: "The gravitational force is the attractive force that exists between any two objects with mass."
            },
            {
                question: "What is the SI unit of luminous intensity?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 0,
                explanation: "The candela (cd) is the SI base unit of luminous intensity."
            },
            {
                question: "What is the process of heat transfer through a fluid (liquid or gas) called?",
                options: ["Conduction", "Convection", "Radiation", "Insulation"],
                correctIndex: 1,
                explanation: "Convection is the transfer of heat by the movement of a fluid."
            },
            {
                question: "What is the sound barrier?",
                options: ["The speed of sound", "The speed of light", "The speed of a rocket", "The speed of an airplane"],
                correctIndex: 0,
                explanation: "The sound barrier is the speed of sound, which is about 343 m/s in dry air."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Newton", "Joule", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the law of conservation of momentum?",
                options: ["Momentum is always constant", "Momentum is always conserved in a closed system", "Momentum is always conserved in an open system", "Momentum is not a real concept"],
                correctIndex: 1,
                explanation: "The law of conservation of momentum states that the total momentum of a closed system remains constant."
            },
            {
                question: "What is the SI unit of magnetic field strength?",
                options: ["Tesla", "Volt", "Ampere", "Ohm"],
                correctIndex: 0,
                explanation: "The tesla (T) is the SI unit of magnetic field strength."
            },
            {
                question: "Which of these is a fundamental particle?",
                options: ["Proton", "Neutron", "Electron", "Atom"],
                correctIndex: 2,
                explanation: "An electron is a fundamental particle; protons and neutrons are made of quarks."
            },
            {
                question: "What is the SI unit of work?",
                options: ["Watt", "Joule", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The joule (J) is the SI unit of work."
            },
            {
                question: "What is the process of converting light energy into electrical energy?",
                options: ["Photoelectric effect", "Electrolysis", "Nuclear fission", "Photosynthesis"],
                correctIndex: 0,
                explanation: "The photoelectric effect is the emission of electrons when electromagnetic radiation, such as light, hits a material."
            },
            {
                question: "What is the speed of a sound wave in water compared to air?",
                options: ["Faster", "Slower", "The same", "Depends on temperature"],
                correctIndex: 0,
                explanation: "Sound waves travel faster in water than in air because water is denser and the molecules are closer together."
            },
            {
                question: "Which of these is a type of electromagnetic radiation?",
                options: ["Sound waves", "Radio waves", "Seismic waves", "Shock waves"],
                correctIndex: 1,
                explanation: "Radio waves are a type of electromagnetic radiation, along with light, X-rays, and gamma rays."
            },
            {
                question: "What is the SI unit of volume?",
                options: ["Liter", "Cubic meter", "Gallon", "Fluid ounce"],
                correctIndex: 1,
                explanation: "The cubic meter (m³) is the SI unit of volume."
            },
            {
                question: "What is the principle behind a rocket's propulsion?",
                options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"],
                correctIndex: 2,
                explanation: "A rocket's propulsion is based on Newton's Third Law: for every action (the expulsion of gas), there is an equal and opposite reaction (the rocket's forward motion)."
            },
            {
                question: "What is the term for the total energy of a system?",
                options: ["Kinetic energy", "Potential energy", "Mechanical energy", "Thermal energy"],
                correctIndex: 2,
                explanation: "Mechanical energy is the sum of kinetic energy and potential energy in a system."
            },
            {
                question: "What is the SI unit of capacitance?",
                options: ["Volt", "Farad", "Ohm", "Ampere"],
                correctIndex: 1,
                explanation: "The farad (F) is the SI unit of capacitance."
            },
            {
                question: "What is a circuit with only one path for the current to flow called?",
                options: ["Parallel circuit", "Series circuit", "Complex circuit", "Simple circuit"],
                correctIndex: 1,
                explanation: "A series circuit has only one path for the current to flow through all components."
            },
            {
                question: "What is the speed of sound at sea level and 20°C?",
                options: ["343 m/s", "1484 m/s", "5120 m/s", "299,792,458 m/s"],
                correctIndex: 0,
                explanation: "The speed of sound in dry air at 20°C is approximately 343 m/s."
            },
            {
                question: "What is the term for a material that allows electricity to flow through it easily?",
                options: ["Insulator", "Conductor", "Semiconductor", "Resistor"],
                correctIndex: 1,
                explanation: "A conductor is a material that conducts heat or electricity."
            },
            {
                question: "What is the unit for momentum?",
                options: ["kg⋅m/s", "Joule", "Watt", "Newton-meter"],
                correctIndex: 0,
                explanation: "The unit for momentum is kg⋅m/s."
            },
            {
                question: "What is the SI unit for electric potential difference?",
                options: ["Ampere", "Ohm", "Volt", "Coulomb"],
                correctIndex: 2,
                explanation: "The volt (V) is the SI unit for electric potential difference."
            },
            {
                question: "What is the process of nuclear fusion?",
                options: ["Splitting of a large nucleus", "Combining of two small nuclei", "Radioactive decay", "Breaking down of a proton"],
                correctIndex: 1,
                explanation: "Nuclear fusion is the process by which two or more atomic nuclei combine to form a single heavier nucleus."
            },
            {
                question: "Which type of mirror is used in headlights of a car?",
                options: ["Plane mirror", "Convex mirror", "Concave mirror", "Spherical mirror"],
                correctIndex: 2,
                explanation: "Concave mirrors are used in car headlights because they focus light into a strong, parallel beam."
            },
            {
                question: "What is the phenomenon of a sound wave bending around a corner?",
                options: ["Reflection", "Refraction", "Diffraction", "Interference"],
                correctIndex: 2,
                explanation: "Diffraction is the bending of waves as they pass around an obstacle or through an opening."
            },
            {
                question: "What is the SI unit of magnetic flux?",
                options: ["Tesla", "Weber", "Henry", "Farad"],
                correctIndex: 1,
                explanation: "The weber (Wb) is the SI unit of magnetic flux."
            },
            {
                question: "Who discovered the electron?",
                options: ["J.J. Thomson", "Ernest Rutherford", "Niels Bohr", "James Chadwick"],
                correctIndex: 0,
                explanation: "J.J. Thomson discovered the electron in 1897."
            },
            {
                question: "What is the formula for work?",
                options: ["W = Fd", "W = F/d", "W = Fd²", "W = F²d"],
                correctIndex: 0,
                explanation: "Work (W) is calculated as force (F) times distance (d), so W = Fd."
            },
            {
                question: "What is the SI unit of electric field strength?",
                options: ["Volt", "Newton per coulomb", "Joule", "Watt"],
                correctIndex: 1,
                explanation: "The SI unit of electric field strength is newtons per coulomb (N/C)."
            },
            {
                question: "What is the property of an object to resist changes in its state of motion?",
                options: ["Force", "Inertia", "Momentum", "Gravity"],
                correctIndex: 1,
                explanation: "Inertia is the resistance of any physical object to any change in its state of motion."
            },
            {
                question: "What is the process of a liquid turning into a gas?",
                options: ["Melting", "Sublimation", "Vaporization", "Condensation"],
                correctIndex: 2,
                explanation: "Vaporization is the process of a substance turning from a liquid to a gas."
            },
            {
                question: "What is the SI unit of temperature?",
                options: ["Fahrenheit", "Celsius", "Kelvin", "Rankine"],
                correctIndex: 2,
                explanation: "The kelvin (K) is the SI unit of temperature."
            },
            {
                question: "What is the name of the scientific instrument that measures pressure?",
                options: ["Thermometer", "Barometer", "Ammeter", "Voltmeter"],
                correctIndex: 1,
                explanation: "A barometer is a scientific instrument used to measure atmospheric pressure."
            },
            {
                question: "What is the SI unit of power?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The watt (W) is the SI unit of power."
            },
            {
                question: "What is the formula for Ohm's Law?",
                options: ["F = ma", "E = mc²", "P = IV", "V = IR"],
                correctIndex: 3,
                explanation: "Ohm's Law states that the voltage across a conductor is directly proportional to the current flowing through it (V = IR)."
            },
            {
                question: "What is the boiling point of water at standard atmospheric pressure?",
                options: ["0°C", "50°C", "100°C", "212°C"],
                correctIndex: 2,
                explanation: "The boiling point of water at standard atmospheric pressure is 100°C or 212°F."
            },
            {
                question: "Which of the following is an example of a scalar quantity?",
                options: ["Force", "Velocity", "Distance", "Acceleration"],
                correctIndex: 2,
                explanation: "Distance is a scalar quantity, as it only has magnitude, while the others are vector quantities."
            },
            {
                question: "What is the SI unit of temperature?",
                options: ["Fahrenheit", "Celsius", "Kelvin", "Rankine"],
                correctIndex: 2,
                explanation: "The kelvin (K) is the base unit of temperature in the International System of Units (SI)."
            },
            {
                question: "Which of these is an insulator?",
                options: ["Copper", "Aluminum", "Rubber", "Silver"],
                correctIndex: 2,
                explanation: "Rubber is a good electrical insulator, meaning it resists the flow of electric current."
            },
            {
                question: "What is the SI unit of energy?",
                options: ["Watt", "Newton", "Joule", "Pascal"],
                correctIndex: 2,
                explanation: "The joule (J) is the SI unit of energy."
            },
            {
                question: "What type of energy is stored in a compressed spring?",
                options: ["Kinetic energy", "Potential energy", "Chemical energy", "Thermal energy"],
                correctIndex: 1,
                explanation: "Potential energy is the stored energy of an object due to its position or configuration."
            },
            {
                question: "Which of these is a non-renewable energy source?",
                options: ["Solar", "Wind", "Fossil Fuels", "Geothermal"],
                correctIndex: 2,
                explanation: "Fossil fuels (coal, oil, natural gas) are non-renewable as they take millions of years to form."
            },
            {
                question: "What is the SI unit of pressure?",
                options: ["Pascal", "Bar", "Atmosphere", "Torr"],
                correctIndex: 0,
                explanation: "The pascal (Pa) is the SI unit of pressure."
            },
            {
                question: "What is the bending of light as it passes from one medium to another called?",
                options: ["Reflection", "Refraction", "Diffraction", "Dispersion"],
                correctIndex: 1,
                explanation: "Refraction is the change in direction of light as it passes from one medium to another."
            },
            {
                question: "Who proposed the laws of planetary motion?",
                options: ["Galileo Galilei", "Johannes Kepler", "Nicolaus Copernicus", "Isaac Newton"],
                correctIndex: 1,
                explanation: "Johannes Kepler formulated the three laws of planetary motion."
            },
            {
                question: "What is the name of the phenomenon where an object's mass increases with its velocity?",
                options: ["Time dilation", "Length contraction", "Relativistic mass", "Gravitational lensing"],
                correctIndex: 2,
                explanation: "Relativistic mass is the concept that the mass of a body increases as its speed approaches the speed of light."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Volt", "Ampere", "Coulomb", "Farad"],
                correctIndex: 2,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "What is the force of attraction between two masses called?",
                options: ["Electromagnetic force", "Gravitational force", "Strong force", "Weak force"],
                correctIndex: 1,
                explanation: "The gravitational force is the attractive force that exists between any two objects with mass."
            },
            {
                question: "What is the SI unit of luminous intensity?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 0,
                explanation: "The candela (cd) is the SI base unit of luminous intensity."
            },
            {
                question: "What is the process of heat transfer through a fluid (liquid or gas) called?",
                options: ["Conduction", "Convection", "Radiation", "Insulation"],
                correctIndex: 1,
                explanation: "Convection is the transfer of heat by the movement of a fluid."
            },
            {
                question: "What is the sound barrier?",
                options: ["The speed of sound", "The speed of light", "The speed of a rocket", "The speed of an airplane"],
                correctIndex: 0,
                explanation: "The sound barrier is the speed of sound, which is about 343 m/s in dry air."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Newton", "Joule", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the law of conservation of momentum?",
                options: ["Momentum is always constant", "Momentum is always conserved in a closed system", "Momentum is always conserved in an open system", "Momentum is not a real concept"],
                correctIndex: 1,
                explanation: "The law of conservation of momentum states that the total momentum of a closed system remains constant."
            },
            {
                question: "What is the SI unit of magnetic field strength?",
                options: ["Tesla", "Volt", "Ampere", "Ohm"],
                correctIndex: 0,
                explanation: "The tesla (T) is the SI unit of magnetic field strength."
            },
            {
                question: "Which of these is a fundamental particle?",
                options: ["Proton", "Neutron", "Electron", "Atom"],
                correctIndex: 2,
                explanation: "An electron is a fundamental particle; protons and neutrons are made of quarks."
            },
            {
                question: "What is the SI unit of work?",
                options: ["Watt", "Joule", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The joule (J) is the SI unit of work."
            },
            {
                question: "What is the process of converting light energy into electrical energy?",
                options: ["Photoelectric effect", "Electrolysis", "Nuclear fission", "Photosynthesis"],
                correctIndex: 0,
                explanation: "The photoelectric effect is the emission of electrons when electromagnetic radiation, such as light, hits a material."
            },
            {
                question: "What is the speed of a sound wave in water compared to air?",
                options: ["Faster", "Slower", "The same", "Depends on temperature"],
                correctIndex: 0,
                explanation: "Sound waves travel faster in water than in air because water is denser and the molecules are closer together."
            },
            {
                question: "Which of these is a type of electromagnetic radiation?",
                options: ["Sound waves", "Radio waves", "Seismic waves", "Shock waves"],
                correctIndex: 1,
                explanation: "Radio waves are a type of electromagnetic radiation, along with light, X-rays, and gamma rays."
            },
            {
                question: "What is the SI unit of volume?",
                options: ["Liter", "Cubic meter", "Gallon", "Fluid ounce"],
                correctIndex: 1,
                explanation: "The cubic meter (m³) is the SI unit of volume."
            },
            {
                question: "What is the principle behind a rocket's propulsion?",
                options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"],
                correctIndex: 2,
                explanation: "A rocket's propulsion is based on Newton's Third Law: for every action (the expulsion of gas), there is an equal and opposite reaction (the rocket's forward motion)."
            },
            {
                question: "What is the term for the total energy of a system?",
                options: ["Kinetic energy", "Potential energy", "Mechanical energy", "Thermal energy"],
                correctIndex: 2,
                explanation: "Mechanical energy is the sum of kinetic energy and potential energy in a system."
            },
            {
                question: "What is the SI unit of capacitance?",
                options: ["Volt", "Farad", "Ohm", "Ampere"],
                correctIndex: 1,
                explanation: "The farad (F) is the SI unit of capacitance."
            },
            {
                question: "What is a circuit with only one path for the current to flow called?",
                options: ["Parallel circuit", "Series circuit", "Complex circuit", "Simple circuit"],
                correctIndex: 1,
                explanation: "A series circuit has only one path for the current to flow through all components."
            },
            {
                question: "What is the speed of sound at sea level and 20°C?",
                options: ["343 m/s", "1484 m/s", "5120 m/s", "299,792,458 m/s"],
                correctIndex: 0,
                explanation: "The speed of sound in dry air at 20°C is approximately 343 m/s."
            },
            {
                question: "What is the term for a material that allows electricity to flow through it easily?",
                options: ["Insulator", "Conductor", "Semiconductor", "Resistor"],
                correctIndex: 1,
                explanation: "A conductor is a material that conducts heat or electricity."
            },
            {
                question: "What is the unit of electric power?",
                options: ["Watt", "Joule", "Volt", "Ampere"],
                correctIndex: 0,
                explanation: "The watt (W) is the unit of electric power."
            },
            {
                question: "Who is known for the law of universal gravitation?",
                options: ["Isaac Newton", "Albert Einstein", "Galileo Galilei", "Stephen Hawking"],
                correctIndex: 0,
                explanation: "Isaac Newton formulated the law of universal gravitation."
            },
            {
                question: "What is the SI unit of momentum?",
                options: ["N⋅s", "kg⋅m/s", "J⋅s", "W⋅s"],
                correctIndex: 1,
                explanation: "The SI unit of momentum is kg⋅m/s, which is equivalent to N⋅s."
            },
            {
                question: "Which of the following is a unit of energy?",
                options: ["Watt", "Newton", "Calorie", "Pascal"],
                correctIndex: 2,
                explanation: "The calorie is a non-SI unit of energy, but it is a common unit for energy measurement."
            },
            {
                question: "What is the SI unit for electric current?",
                options: ["Ampere", "Volt", "Ohm", "Farad"],
                correctIndex: 0,
                explanation: "The ampere (A) is the SI unit for electric current."
            },
            {
                question: "What is the phenomenon of a wave bouncing off a surface called?",
                options: ["Refraction", "Reflection", "Diffraction", "Interference"],
                correctIndex: 1,
                explanation: "Reflection is the change in direction of a wavefront at an interface between two different media."
            },
            {
                question: "What is the main component of a star?",
                options: ["Rock", "Water", "Gas", "Metal"],
                correctIndex: 2,
                explanation: "Stars are primarily composed of hot gas, mainly hydrogen and helium."
            },
            {
                question: "What is the SI unit of luminous flux?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 1,
                explanation: "The lumen (lm) is the SI unit of luminous flux."
            },
            {
                question: "What is a black hole?",
                options: ["A dead star", "A region of spacetime with intense gravity", "A type of galaxy", "A new star forming"],
                correctIndex: 1,
                explanation: "A black hole is a region of spacetime where gravity is so strong that nothing—not even light—can escape."
            },
            {
                question: "What is the SI unit of magnetic field?",
                options: ["Tesla", "Gauss", "Oersted", "Maxwell"],
                correctIndex: 0,
                explanation: "The tesla (T) is the SI unit of magnetic field strength."
            },
            {
                question: "What is the main force acting on a falling object?",
                options: ["Tension", "Friction", "Gravity", "Normal force"],
                correctIndex: 2,
                explanation: "The main force acting on a falling object is gravity."
            },
            {
                question: "What is the purpose of a capacitor in a circuit?",
                options: ["To store electrical energy", "To generate power", "To increase resistance", "To measure voltage"],
                correctIndex: 0,
                explanation: "A capacitor is a passive two-terminal electrical component used to store energy electrostatically in an electric field."
            },
            {
                question: "What is the SI unit of resistance?",
                options: ["Ohm", "Volt", "Ampere", "Farad"],
                correctIndex: 0,
                explanation: "The ohm (Ω) is the SI unit of resistance."
            },
            {
                question: "What is the name of the theory that describes the origin of the universe?",
                options: ["The Big Bang Theory", "The Steady State Theory", "The Oscillating Universe Theory", "The Multiverse Theory"],
                correctIndex: 0,
                explanation: "The Big Bang Theory is the leading explanation for how the universe began."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Coulomb", "Volt", "Ampere", "Farad"],
                correctIndex: 0,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "Which type of lens is used to correct farsightedness?",
                options: ["Concave lens", "Convex lens", "Cylindrical lens", "Toric lens"],
                correctIndex: 1,
                explanation: "A convex lens is used to correct farsightedness (hyperopia) by converging light rays."
            },
            {
                question: "What is the phenomenon where a changing magnetic field creates an electric current?",
                options: ["Ohm's Law", "Faraday's Law of Induction", "Lenz's Law", "Kirchhoff's Law"],
                correctIndex: 1,
                explanation: "Faraday's Law of Induction describes how a changing magnetic field can induce an electric current."
            },
            {
                question: "What is the SI unit of length?",
                options: ["Meter", "Centimeter", "Kilometer", "Mile"],
                correctIndex: 0,
                explanation: "The meter (m) is the SI unit of length."
            },
            {
                question: "What is a photon?",
                options: ["A particle of sound", "A particle of light", "A particle of matter", "A particle of an atom"],
                correctIndex: 1,
                explanation: "A photon is a fundamental particle of light and all other forms of electromagnetic radiation."
            },
            {
                question: "What is the law of conservation of mass?",
                options: ["Mass is always conserved", "Mass cannot be created or destroyed", "Mass is proportional to energy", "Mass can be destroyed but not created"],
                correctIndex: 1,
                explanation: "The law of conservation of mass states that mass cannot be created or destroyed in a chemical reaction."
            },
            {
                question: "What is the main force responsible for tides?",
                options: ["Solar wind", "Earth's rotation", "Gravitational pull of the Moon and Sun", "Atmospheric pressure"],
                correctIndex: 2,
                explanation: "The gravitational pull of the Moon and, to a lesser extent, the Sun, are the primary forces causing tides."
            },
            {
                question: "What is the SI unit of time?",
                options: ["Minute", "Hour", "Second", "Day"],
                correctIndex: 2,
                explanation: "The second (s) is the SI base unit of time."
            },
            {
                question: "What is the process of a gas turning into a liquid?",
                options: ["Condensation", "Vaporization", "Sublimation", "Freezing"],
                correctIndex: 0,
                explanation: "Condensation is the process of a gas turning into a liquid."
            },
            {
                question: "What is the SI unit of electric potential?",
                options: ["Volt", "Joule", "Watt", "Ohm"],
                correctIndex: 0,
                explanation: "The volt (V) is the SI unit of electric potential."
            },
            {
                question: "What is the name of the force that opposes motion?",
                options: ["Gravity", "Tension", "Friction", "Magnetism"],
                correctIndex: 2,
                explanation: "Friction is the force that resists the movement of one surface over another."
            },
            {
                question: "What is the speed of light in a vacuum?",
                options: ["300,000 km/s", "299,792,458 m/s", "3 x 10⁸ km/s", "3 x 10⁹ m/s"],
                correctIndex: 1,
                explanation: "The exact speed of light in a vacuum is 299,792,458 meters per second."
            },
            {
                question: "What is the SI unit of mass?",
                options: ["Gram", "Kilogram", "Pound", "Ounce"],
                correctIndex: 1,
                explanation: "The kilogram (kg) is the SI base unit of mass."
            },
            {
                question: "What is the process of splitting an atomic nucleus?",
                options: ["Fusion", "Fission", "Radioactive decay", "Combustion"],
                correctIndex: 1,
                explanation: "Nuclear fission is the process of splitting a heavy atomic nucleus into two or more smaller nuclei."
            },
            {
                question: "Which of these is a scalar quantity?",
                options: ["Velocity", "Acceleration", "Displacement", "Distance"],
                correctIndex: 3,
                explanation: "Distance is a scalar quantity, as it only has magnitude and no direction."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Decibel", "Pascal", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the name of the region of space with a gravitational pull so strong that nothing, not even light, can escape?",
                options: ["Neutron star", "White dwarf", "Black hole", "Quasar"],
                correctIndex: 2,
                explanation: "A black hole is a region of spacetime where gravity prevents anything from escaping."
            },
            {
                question: "What is the SI unit of energy?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 0,
                explanation: "The joule (J) is the SI unit of energy."
            },
            {
                question: "What is a light-year?",
                options: ["A unit of time", "A unit of distance", "A unit of speed", "A unit of brightness"],
                correctIndex: 1,
                explanation: "A light-year is a unit of distance used to measure astronomical distances."
            },
            {
                question: "What is the SI unit of power?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 1,
                explanation: "The watt (W) is the SI unit of power."
            },
            {
                question: "What is the name of the phenomenon where an electric current produces a magnetic field?",
                options: ["Electrolysis", "Electromagnetism", "Photoelectric effect", "Nuclear induction"],
                correctIndex: 1,
                explanation: "Electromagnetism is the study of the interaction between electric currents and magnetic fields."
            },
            {
                question: "What is the term for the process of heat transfer by direct contact?",
                options: ["Conduction", "Convection", "Radiation", "Insulation"],
                correctIndex: 0,
                explanation: "Conduction is the transfer of heat through direct contact between molecules."
            },
            {
                question: "What is the formula for potential energy?",
                options: ["PE = mgh", "PE = 1/2 mv²", "PE = V x I", "PE = P/t"],
                correctIndex: 0,
                explanation: "The formula for potential energy (PE) due to gravity is PE = mass × gravity × height (mgh)."
            },
            {
                question: "What is the SI unit of force?",
                options: ["Newton", "Joule", "Watt", "Pascal"],
                correctIndex: 0,
                explanation: "The newton (N) is the SI unit of force."
            },
            {
                question: "What is the SI unit of luminous intensity?",
                options: ["Candela", "Lumen", "Lux", "Watt"],
                correctIndex: 0,
                explanation: "The candela (cd) is the SI base unit of luminous intensity."
            },
            {
                question: "What is the SI unit of electric charge?",
                options: ["Volt", "Ampere", "Coulomb", "Farad"],
                correctIndex: 2,
                explanation: "The coulomb (C) is the SI unit of electric charge."
            },
            {
                question: "What is the SI unit of time?",
                options: ["Second", "Minute", "Hour", "Day"],
                correctIndex: 0,
                explanation: "The second (s) is the SI base unit of time."
            },
            {
                question: "What is the SI unit of mass?",
                options: ["Kilogram", "Gram", "Pound", "Ounce"],
                correctIndex: 0,
                explanation: "The kilogram (kg) is the SI base unit of mass."
            },
            {
                question: "What is the SI unit of electric current?",
                options: ["Ampere", "Volt", "Ohm", "Farad"],
                correctIndex: 0,
                explanation: "The ampere (A) is the SI unit of electric current."
            },
            {
                question: "What is the SI unit of length?",
                options: ["Meter", "Centimeter", "Kilometer", "Mile"],
                correctIndex: 0,
                explanation: "The meter (m) is the SI base unit of length."
            },
            {
                question: "What is the SI unit of temperature?",
                options: ["Kelvin", "Celsius", "Fahrenheit", "Rankine"],
                correctIndex: 0,
                explanation: "The kelvin (K) is the SI base unit of temperature."
            },
            {
                question: "What is the SI unit of amount of substance?",
                options: ["Mole", "Kilogram", "Gram", "Liter"],
                correctIndex: 0,
                explanation: "The mole (mol) is the SI unit for the amount of substance."
            },
            {
                question: "What is the SI unit of thermodynamic temperature?",
                options: ["Kelvin", "Celsius", "Fahrenheit", "Rankine"],
                correctIndex: 0,
                explanation: "The kelvin (K) is the SI base unit for thermodynamic temperature."
            },
            {
                question: "What is the SI unit of frequency?",
                options: ["Hertz", "Decibel", "Pascal", "Watt"],
                correctIndex: 0,
                explanation: "The hertz (Hz) is the SI unit of frequency."
            },
            {
                question: "What is the SI unit of electric potential?",
                options: ["Volt", "Joule", "Watt", "Ohm"],
                correctIndex: 0,
                explanation: "The volt (V) is the SI unit of electric potential."
            },
            {
                question: "What is the SI unit of capacitance?",
                options: ["Farad", "Coulomb", "Volt", "Ampere"],
                correctIndex: 0,
                explanation: "The farad (F) is the SI unit of capacitance."
            },
            {
                question: "What is the SI unit of inductance?",
                options: ["Henry", "Farad", "Ohm", "Volt"],
                correctIndex: 0,
                explanation: "The henry (H) is the SI unit of inductance."
            },
            {
                question: "What is the SI unit of magnetic flux?",
                options: ["Weber", "Tesla", "Henry", "Farad"],
                correctIndex: 0,
                explanation: "The weber (Wb) is the SI unit of magnetic flux."
            },
            {
                question: "What is the SI unit of pressure?",
                options: ["Pascal", "Bar", "Atmosphere", "Torr"],
                correctIndex: 0,
                explanation: "The pascal (Pa) is the SI unit of pressure."
            },
            {
                question: "What is the SI unit of force?",
                options: ["Newton", "Joule", "Watt", "Pascal"],
                correctIndex: 0,
                explanation: "The newton (N) is the SI unit of force."
            },
            {
                question: "What is the SI unit of energy?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 0,
                explanation: "The joule (J) is the SI unit of energy."
            },
            {
                question: "What is the SI unit of power?",
                options: ["Watt", "Joule", "Newton", "Pascal"],
                correctIndex: 0,
                explanation: "The watt (W) is the SI unit of power."
            },
            {
                question: "What is the SI unit of work?",
                options: ["Joule", "Watt", "Newton", "Pascal"],
                correctIndex: 0,
                explanation: "The joule (J) is the SI unit of work."
            },
            {
                question: "What is the SI unit of momentum?",
                options: ["kg⋅m/s", "N⋅s", "J⋅s", "W⋅s"],
                correctIndex: 0,
                explanation: "The kg⋅m/s is the SI unit of momentum."
            },
            {
                question: "What is the SI unit of angular velocity?",
                options: ["rad/s", "m/s", "Hz", "s"],
                correctIndex: 0,
                explanation: "The radian per second (rad/s) is the SI unit of angular velocity."
            },
            {
                question: "What is the SI unit of torque?",
                options: ["N⋅m", "J", "W", "Pa"],
                correctIndex: 0,
                explanation: "The newton-meter (N⋅m) is the SI unit of torque."
            },
            {
                question: "What is the SI unit of density?",
                options: ["kg/m³", "g/cm³", "kg/L", "g/L"],
                correctIndex: 0,
                explanation: "The kilogram per cubic meter (kg/m³) is the SI unit of density."
            }
        ];
        
        const puzzles = [
            {
                type: 'scramble',
                scrambled: 'LOCITYVE',
                answer: 'VELOCITY',
                hint: 'It is a vector quantity that describes both speed and direction.'
            },
            {
                type: 'scramble',
                scrambled: 'RENEWTON',
                answer: 'NEWTON',
                hint: 'An English physicist who is considered one of the most influential scientists of all time.'
            },
            {
                type: 'scramble',
                scrambled: 'RENERGYG',
                answer: 'ENERGY',
                hint: 'The capacity to do work.'
            },
            {
                type: 'scramble',
                scrambled: 'MAERTURETPE',
                answer: 'TEMPERATURE',
                hint: 'A measure of the hotness or coldness of an object.'
            },
            {
                type: 'scramble',
                scrambled: 'GRAVITY',
                answer: 'GRAVITY',
                hint: 'A fundamental force of nature that causes objects with mass to be attracted to one another.'
            },
            {
                type: 'scramble',
                scrambled: 'NOISSIM',
                answer: 'FISSION',
                hint: 'The splitting of a heavy atomic nucleus.'
            },
            {
                type: 'scramble',
                scrambled: 'CINTIEK',
                answer: 'KINETIC',
                hint: 'Related to motion.'
            },
            {
                type: 'scramble',
                scrambled: 'RULIQUID',
                answer: 'LIQUID',
                hint: 'A state of matter that has a definite volume but no fixed shape.'
            },
            {
                type: 'scramble',
                scrambled: 'WERTAP',
                answer: 'POWER',
                hint: 'The rate at which work is done.'
            },
            {
                type: 'scramble',
                scrambled: 'THILG',
                answer: 'LIGHT',
                hint: 'Electromagnetic radiation that is visible to the human eye.'
            },
            {
                type: 'scramble',
                scrambled: 'CUELELMON',
                answer: 'MOLECULE',
                hint: 'The smallest particle of a substance that retains all the physical and chemical properties of the substance.'
            },
            {
                type: 'scramble',
                scrambled: 'SIROSTERE',
                answer: 'RESISTOR',
                hint: 'A passive two-terminal electrical component that implements electrical resistance as a circuit element.'
            },
            {
                type: 'scramble',
                scrambled: 'NOLBOM',
                answer: 'OHM',
                hint: 'The SI unit of electrical resistance.'
            },
            {
                type: 'scramble',
                scrambled: 'TORECCELNI',
                answer: 'ELECTRON',
                hint: 'A stable subatomic particle with a negative charge.'
            },
            {
                type: 'scramble',
                scrambled: 'SMEINMOMUT',
                answer: 'MOMENTUM',
                hint: 'The quantity of motion of a moving body.'
            },
            {
                type: 'scramble',
                scrambled: 'MOGUASS',
                answer: 'GAUSS',
                hint: 'A unit of magnetic induction.'
            },
            {
                type: 'scramble',
                scrambled: 'LAUSPAC',
                answer: 'PASCAL',
                hint: 'The SI unit of pressure.'
            },
            {
                type: 'scramble',
                scrambled: 'MRECHIDASE',
                answer: 'ARCHIMEDES',
                hint: 'A Greek mathematician who discovered the principle of buoyancy.'
            },
            {
                type: 'scramble',
                scrambled: 'EELTIR',
                answer: 'TESLA',
                hint: 'The SI unit of magnetic field strength.'
            },
            {
                type: 'scramble',
                scrambled: 'TROLV',
                answer: 'VOLT',
                hint: 'The SI unit of electric potential.'
            }
        ];


        let currentQuestionIndex = 0;
        let userScore = 0;

        // Navigation
        const sections = document.querySelectorAll('main section');
        const navButtons = document.querySelectorAll('nav button');

        function showSection(sectionId) {
            sections.forEach(section => {
                section.classList.add('hidden');
            });
            const activeSection = document.getElementById(sectionId);
            activeSection.classList.remove('hidden');
            activeSection.classList.add('fade-in');
        }

        navButtons.forEach(btn => {
            btn.addEventListener('click', () => showSection(btn.id.replace('Btn', 'Section') || 'homepage'));
        });

        document.getElementById('startMcq').addEventListener('click', () => showSection('mcqSection'));
        document.getElementById('playPuzzles').addEventListener('click', () => showSection('puzzleSection'));
        document.getElementById('viewLeaderboard').addEventListener('click', () => showSection('leaderboardSection'));

        // MCQ Logic
        const mcqSection = document.getElementById('mcqSection');
        const questionText = document.getElementById('questionText');
        const optionsContainer = document.getElementById('optionsContainer');
        const explanationContainer = document.getElementById('explanationContainer');
        const explanationText = document.getElementById('explanationText');
        const scoreSpan = document.getElementById('score');
        const progressBar = document.getElementById('progressBar');
        const currentQuestionSpan = document.getElementById('currentQuestion');
        const totalQuestionsSpan = document.getElementById('totalQuestions');
        const prevButton = document.getElementById('prevQuestion');
        const nextButton = document.getElementById('nextQuestion');

        totalQuestionsSpan.textContent = questions.length;

        function loadQuestion() {
            const question = questions[currentQuestionIndex];
            if (!question) {
                // End of quiz or invalid index
                alert(`Quiz finished! Your final score is: ${userScore}`);
                return;
            }

            questionText.textContent = question.question;
            optionsContainer.innerHTML = '';
            
            question.options.forEach((option, index) => {
                const optionDiv = document.createElement('div');
                optionDiv.className = 'option p-4 border border-gray-300 rounded-lg transition-all transform';
                optionDiv.innerHTML = `<span class="font-medium">${String.fromCharCode(65 + index)})</span> ${option}`;
                optionDiv.addEventListener('click', () => handleAnswer(optionDiv, index, question));
                optionsContainer.appendChild(optionDiv);
            });

            currentQuestionSpan.textContent = currentQuestionIndex + 1;
            progressBar.style.width = `${((currentQuestionIndex + 1) / questions.length) * 100}%`;
            
            prevButton.disabled = currentQuestionIndex === 0;
            nextButton.disabled = false;
            explanationContainer.classList.add('hidden');
        }

        function handleAnswer(selectedOption, selectedIndex, question) {
            optionsContainer.querySelectorAll('.option').forEach(option => option.style.pointerEvents = 'none');
            
            if (selectedIndex === question.correctIndex) {
                selectedOption.classList.add('correct');
                userScore += 10;
            } else {
                selectedOption.classList.add('incorrect');
                const correctOption = optionsContainer.children[question.correctIndex];
                correctOption.classList.add('correct');
            }
            scoreSpan.textContent = userScore;
            explanationText.textContent = question.explanation;
            explanationContainer.classList.remove('hidden');
        }

        prevButton.addEventListener('click', () => {
            if (currentQuestionIndex > 0) {
                currentQuestionIndex--;
                loadQuestion();
            }
        });

        nextButton.addEventListener('click', () => {
            if (currentQuestionIndex < questions.length - 1) {
                currentQuestionIndex++;
                loadQuestion();
            }
        });

        // Puzzle Logic
        const puzzleContainer = document.getElementById('puzzleContainer');

        function generatePuzzles() {
            puzzleContainer.innerHTML = '';
            puzzles.forEach((puzzle, index) => {
                const puzzleCard = document.createElement('div');
                puzzleCard.className = 'bg-white rounded-xl shadow-lg p-6 card-hover';
                
                if (puzzle.type === 'scramble') {
                    puzzleCard.innerHTML = `
                        <h3 class="text-xl font-semibold mb-4 text-indigo-700">Word Scramble</h3>
                        <p class="text-gray-600 mb-4">Unscramble the physics term: <strong>${puzzle.scrambled}</strong></p>
                        <div class="space-y-4">
                            <div class="p-3 bg-indigo-50 rounded-lg">
                                <p class="font-medium mb-2">Hint: ${puzzle.hint}</p>
                                <input type="text" class="border rounded px-3 py-2 w-full text-lg" placeholder="Unscrambled word">
                            </div>
                        </div>
                        <button class="check-puzzle-btn mt-4 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700 transition">Check Answer</button>
                        <p class="puzzle-feedback mt-2 font-semibold"></p>
                    `;
                    puzzleCard.querySelector('.check-puzzle-btn').addEventListener('click', () => {
                        const input = puzzleCard.querySelector('input').value.trim().toUpperCase();
                        const feedback = puzzleCard.querySelector('.puzzle-feedback');
                        if (input === puzzle.answer.toUpperCase()) {
                            feedback.textContent = 'Correct! 🎉';
                            feedback.className = 'puzzle-feedback mt-2 font-semibold text-green-600';
                        } else {
                            feedback.textContent = `Incorrect. Try again or check the hint.`;
                            feedback.className = 'puzzle-feedback mt-2 font-semibold text-red-600';
                        }
                    });
                }
                
                puzzleContainer.appendChild(puzzleCard);
            });
        }
        
        // Leaderboard Logic
        function loadLeaderboard() {
            const defaultScores = [{
                name: 'PhysicsWizard',
                score: 950,
                date: '12/08/2023'
            }, {
                name: 'EinsteinFan',
                score: 870,
                date: '11/08/2023'
            }, {
                name: 'QuantumLearner',
                score: 820,
                date: '10/08/2023'
            }, {
                name: 'NewtonApprentice',
                score: 780,
                date: '09/08/2023'
            }, {
                name: 'CurieDevotee',
                score: 720,
                date: '08/08/2023'
            }];
            const leaderboardBody = document.getElementById('leaderboardBody');
            leaderboardBody.innerHTML = '';
            defaultScores.forEach((entry, index) => {
                const row = document.createElement('tr');
                row.className = 'border-b last:border-b-0';
                row.innerHTML = `
                    <td class="py-3"><span class="bg-indigo-100 text-indigo-800 rounded-full px-3 py-1 font-bold">${index + 1}</span></td>
                    <td class="py-3">${entry.name}</td>
                    <td class="py-3 text-right">${entry.score}</td>
                    <td class="py-3 text-right text-sm text-gray-600">${entry.date}</td>
                `;
                leaderboardBody.appendChild(row);
            });
        }
        
        // Initial setup
        document.addEventListener('DOMContentLoaded', () => {
            showSection('homepage');
            loadQuestion();
            generatePuzzles();
            loadLeaderboard();
        });
    </script>
</body>
</html>
