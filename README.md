[lexideck_english_flashcards_spaced_repetition-v5.html](https://github.com/user-attachments/files/36222648/lexideck_english_flashcards_spaced_repetition-v5.html)
<!DOCTYPE html>
<html lang="en" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LexiDeck — English Flashcards & Spaced Repetition</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
          colors: {
            notion: {
              bg: '#FFFFFF',
              sidebar: '#F7F7F5',
              border: '#E9E9E7',
              text: '#37352F',
              muted: '#787774',
              hover: '#EFEFED',
              darkBg: '#191919',
              darkSidebar: '#202020',
              darkBorder: '#2F2F2F',
              darkText: '#D4D4D4',
              darkMuted: '#9B9A97',
              darkHover: '#2C2C2C',
            }
          }
        }
      }
    }
  </script>

  <style>
    .perspective-1000 {
      perspective: 1200px;
    }
    .transform-style-3d {
      transform-style: preserve-3d;
    }
    .backface-hidden {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .rotate-y-180 {
      transform: rotateY(180deg);
    }
    .card-transition {
      transition: transform 0.55s cubic-bezier(0.23, 1, 0.32, 1);
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(156, 163, 175, 0.4);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(156, 163, 175, 0.6);
    }
  </style>
</head>
<body class="bg-notion-bg dark:bg-notion-darkBg text-notion-text dark:text-notion-darkText font-sans antialiased selection:bg-blue-500/20 selection:text-blue-600 transition-colors duration-200">

  <div id="app" class="min-h-screen flex flex-col md:flex-row">
    
    <!-- Mobile Header -->
    <header class="md:hidden flex items-center justify-between px-4 py-3 border-b border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar sticky top-0 z-30">
      <div class="flex items-center gap-2.5 cursor-pointer" onclick="App.navigate('dashboard')">
        <div class="w-7 h-7 rounded-lg bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 flex items-center justify-center font-bold text-sm">L</div>
        <span class="font-semibold tracking-tight text-sm">LexiDeck</span>
      </div>
      <div class="flex items-center gap-2">
        <button onclick="App.toggleTheme()" class="p-2 rounded-lg hover:bg-notion-hover dark:hover:bg-notion-darkHover text-notion-muted" title="Cycle Theme">
          <i id="mobile-theme-icon" class="fa-solid fa-moon"></i>
        </button>
        <button onclick="App.toggleMobileMenu()" class="p-2 rounded-lg hover:bg-notion-hover dark:hover:bg-notion-darkHover">
          <i class="fa-solid fa-bars"></i>
        </button>
      </div>
    </header>

    <!-- Sidebar -->
    <aside id="sidebar" class="hidden md:flex flex-col w-64 shrink-0 border-r border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar p-4 justify-between fixed md:sticky top-0 h-screen z-40 transition-all">
      <div>
        <div class="flex items-center justify-between px-2 py-1.5 mb-6">
          <div class="flex items-center gap-2.5 cursor-pointer" onclick="App.navigate('dashboard')">
            <div class="w-7 h-7 rounded-lg bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 flex items-center justify-center font-bold text-sm shadow-sm">L</div>
            <div>
              <h1 class="font-semibold text-sm tracking-tight leading-none">LexiDeck</h1>
              <span class="text-[11px] text-notion-muted dark:text-notion-darkMuted">English SRS Studio</span>
            </div>
          </div>
          <button onclick="App.toggleMobileMenu()" class="md:hidden p-1.5 rounded-lg hover:bg-notion-hover dark:hover:bg-notion-darkHover">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <nav class="space-y-1">
          <button data-nav="dashboard" onclick="App.navigate('dashboard')" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-house w-4 text-center"></i>
            <span>Dashboard</span>
          </button>
          <button data-nav="study" onclick="App.startStudySession()" class="nav-btn w-full flex items-center justify-between px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <div class="flex items-center gap-3">
              <i class="fa-solid fa-layer-group w-4 text-center"></i>
              <span>Study</span>
            </div>
            <span id="nav-due-badge" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300">0</span>
          </button>
          <button data-nav="flashcard" onclick="App.startReverseFlashcardSession(App.fcDeckFilter)" class="nav-btn w-full flex items-center justify-between px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <div class="flex items-center gap-3">
              <i class="fa-solid fa-clone w-4 text-center"></i>
              <span>Flash Card</span>
            </div>
            <span id="nav-fc-badge" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">0</span>
          </button>
          <button data-nav="decks" onclick="App.navigate('decks')" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-folder-open w-4 text-center"></i>
            <span>Decks & Cards</span>
          </button>
          <button data-nav="editor" onclick="App.openCardEditor()" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-plus w-4 text-center"></i>
            <span>Create Card</span>
          </button>
          <button data-nav="bulk" onclick="App.openBulkImport()" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-file-import w-4 text-center"></i>
            <span>Bulk Import</span>
          </button>
          <button data-nav="stats" onclick="App.navigate('stats')" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-chart-simple w-4 text-center"></i>
            <span>Statistics</span>
          </button>
          <button data-nav="trash" onclick="App.navigate('trash')" class="nav-btn w-full flex items-center justify-between px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <div class="flex items-center gap-3">
              <i class="fa-solid fa-trash-can-arrow-up w-4 text-center"></i>
              <span>Trash & Recovery</span>
            </div>
            <span id="nav-trash-badge" class="hidden text-xs font-semibold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300">0</span>
          </button>
          <button data-nav="settings" onclick="App.navigate('settings')" class="nav-btn w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm font-medium transition-colors">
            <i class="fa-solid fa-gear w-4 text-center"></i>
            <span>Settings</span>
          </button>
        </nav>

        <div class="mt-8 pt-6 border-t border-notion-border dark:border-notion-darkBorder">
          <p class="px-3 text-[11px] font-semibold uppercase tracking-wider text-notion-muted dark:text-notion-darkMuted mb-2">Workspace Backup</p>
          <div class="space-y-1">
            <button onclick="App.exportJSON()" class="w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm text-notion-muted dark:text-notion-darkMuted hover:bg-notion-hover dark:hover:bg-notion-darkHover transition-colors">
              <i class="fa-solid fa-download w-4 text-center"></i>
              <span>Export Backup</span>
            </button>
            <label class="w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm text-notion-muted dark:text-notion-darkMuted hover:bg-notion-hover dark:hover:bg-notion-darkHover cursor-pointer transition-colors">
              <i class="fa-solid fa-upload w-4 text-center"></i>
              <span>Import Backup</span>
              <input type="file" id="import-json-input" accept=".json" class="hidden" onchange="App.importJSON(event)" />
            </label>
          </div>
        </div>
      </div>

      <div class="pt-4 border-t border-notion-border dark:border-notion-darkBorder flex items-center justify-between px-2">
        <button onclick="App.toggleTheme()" class="flex items-center gap-2 text-xs font-medium text-notion-muted dark:text-notion-darkMuted py-1.5 px-2 rounded-lg hover:bg-notion-hover dark:hover:bg-notion-darkHover transition-colors">
          <i id="desktop-theme-icon" class="fa-solid fa-moon"></i>
          <span id="desktop-theme-label">Dark Mode</span>
        </button>
        <span class="text-[11px] text-notion-muted">EN-Only</span>
      </div>
    </aside>

    <!-- Main Viewport -->
    <main class="flex-1 min-w-0 max-w-5xl mx-auto w-full px-4 sm:px-8 py-6 sm:py-10">
      
      <!-- Toast container -->
      <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

      <!-- Confirmation Modal -->
      <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-black/40 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white dark:bg-zinc-900 border border-notion-border dark:border-notion-darkBorder rounded-2xl max-w-sm w-full p-6 shadow-xl">
          <h3 id="confirm-title" class="text-base font-semibold mb-2">Confirm Action</h3>
          <p id="confirm-message" class="text-sm text-notion-muted dark:text-notion-darkMuted mb-6">Are you sure you want to proceed?</p>
          <div class="flex justify-end gap-2">
            <button id="confirm-cancel-btn" class="px-4 py-2 rounded-xl text-sm font-medium border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover">Cancel</button>
            <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl text-sm font-medium bg-red-600 text-white hover:bg-red-700">Confirm</button>
          </div>
        </div>
      </div>

      <!-- Transactional JSON Restore Modal -->
      <div id="restore-modal" class="hidden fixed inset-0 z-50 bg-black/45 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white dark:bg-zinc-900 border border-notion-border dark:border-notion-darkBorder rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl space-y-5">
          <div class="flex items-start justify-between gap-3">
            <div>
              <span class="text-[11px] font-semibold uppercase tracking-wider text-blue-600 dark:text-blue-400">Validated Backup File</span>
              <h3 class="text-lg font-bold tracking-tight mt-0.5">Restore Workspace Backup</h3>
            </div>
            <button onclick="App.closeRestoreModal()" class="p-1.5 rounded-lg text-notion-muted hover:bg-notion-hover dark:hover:bg-notion-darkHover">
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>

          <div id="restore-summary-box" class="p-4 rounded-2xl bg-notion-sidebar/70 dark:bg-notion-darkSidebar/70 border border-notion-border dark:border-notion-darkBorder text-xs space-y-2">
            <!-- Populated by JS -->
          </div>

          <div class="space-y-2.5">
            <p class="text-xs font-semibold uppercase tracking-wider text-notion-muted">Choose Restore Strategy</p>
            <label class="flex items-start gap-3 p-3.5 rounded-2xl border border-notion-border dark:border-notion-darkBorder cursor-pointer hover:bg-notion-hover/50 dark:hover:bg-notion-darkHover/50">
              <input type="radio" name="restore-mode" value="merge" checked class="mt-1 accent-zinc-900 dark:accent-zinc-100" />
              <div>
                <div class="text-sm font-semibold">Merge with Existing Data (Safe)</div>
                <p class="text-xs text-notion-muted mt-0.5">Keeps your current decks, cards, and images, adding items from the backup. Duplicate IDs are automatically remapped to prevent conflicts.</p>
              </div>
            </label>
            <label class="flex items-start gap-3 p-3.5 rounded-2xl border border-notion-border dark:border-notion-darkBorder cursor-pointer hover:bg-notion-hover/50 dark:hover:bg-notion-darkHover/50">
              <input type="radio" name="restore-mode" value="replace" class="mt-1 accent-red-600" />
              <div>
                <div class="text-sm font-semibold text-red-600 dark:text-red-400">Replace Existing Workspace</div>
                <p class="text-xs text-notion-muted mt-0.5">Overwrites current decks, cards, settings, history, and IndexedDB images with the backup snapshot (automatic rollback if an error occurs).</p>
              </div>
            </label>
          </div>

          <div class="flex items-center justify-end gap-2.5 pt-2">
            <button type="button" onclick="App.closeRestoreModal()" class="px-4 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder text-sm font-medium hover:bg-notion-hover dark:hover:bg-notion-darkHover">Cancel</button>
            <button type="button" id="restore-confirm-btn" onclick="App.executeTransactionalRestore()" class="px-5 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-semibold shadow-sm hover:opacity-90">
              Restore Backup
            </button>
          </div>
        </div>
      </div>

      <!-- VIEW: DASHBOARD -->
      <section id="view-dashboard" class="space-y-8">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold tracking-tight">Welcome back</h2>
            <p class="text-sm text-notion-muted dark:text-notion-darkMuted mt-1">Review your due cards to reinforce your English vocabulary.</p>
          </div>
          <button onclick="App.startStudySession()" class="inline-flex items-center justify-center gap-2.5 px-5 py-3 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 font-semibold text-sm shadow-sm hover:opacity-90 transition-all cursor-pointer">
            <i class="fa-solid fa-play text-xs"></i>
            <span>Study Now</span>
          </button>
        </div>

        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <div class="flex items-center justify-between text-notion-muted mb-2">
              <span class="text-xs font-medium uppercase tracking-wider">Due Today</span>
              <i class="fa-solid fa-clock text-blue-500"></i>
            </div>
            <div id="dash-due-count" class="text-3xl font-bold tracking-tight">0</div>
          </div>
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <div class="flex items-center justify-between text-notion-muted mb-2">
              <span class="text-xs font-medium uppercase tracking-wider">New Available</span>
              <i class="fa-solid fa-sparkles text-emerald-500"></i>
            </div>
            <div id="dash-new-count" class="text-3xl font-bold tracking-tight">0</div>
          </div>
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <div class="flex items-center justify-between text-notion-muted mb-2">
              <span class="text-xs font-medium uppercase tracking-wider">Total Cards</span>
              <i class="fa-solid fa-layer-group text-purple-500"></i>
            </div>
            <div id="dash-total-count" class="text-3xl font-bold tracking-tight">0</div>
          </div>
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <div class="flex items-center justify-between text-notion-muted mb-2">
              <span class="text-xs font-medium uppercase tracking-wider">Study Streak</span>
              <i class="fa-solid fa-fire text-amber-500"></i>
            </div>
            <div id="dash-streak-count" class="text-3xl font-bold tracking-tight">0 <span class="text-base font-normal text-notion-muted">days</span></div>
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-base font-semibold">Your Decks</h3>
            <button onclick="App.navigate('decks')" class="text-xs font-medium text-blue-600 dark:text-blue-400 hover:underline">Manage all decks &rarr;</button>
          </div>
          <div id="dash-deck-list" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
        </div>
      </section>

      <!-- VIEW: STUDY SESSION (SRS FILL-IN-THE-BLANK) -->
      <section id="view-study" class="hidden flex-col items-center justify-center min-h-[75vh] max-w-2xl mx-auto">
        <div class="w-full flex flex-wrap items-center justify-between gap-2 mb-4">
          <div class="flex items-center gap-2">
            <select id="study-deck-selector" onchange="App.handleStudyDeckChange(this.value)" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-notion-sidebar dark:bg-notion-darkSidebar border border-notion-border dark:border-notion-darkBorder focus:outline-none focus:ring-2 focus:ring-blue-500 max-w-[190px] truncate" title="Select deck to study">
              <option value="all">All Decks</option>
            </select>
            <span id="study-progress-text" class="text-xs text-notion-muted font-medium">Card 1 of 1</span>
          </div>
          <div class="flex items-center gap-1.5">
            <button type="button" onclick="App.shuffleStudyCards()" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2.5 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover" title="Shuffle Study Queue">
              <i class="fa-solid fa-shuffle mr-1"></i> Shuffle
            </button>
            <button type="button" onclick="App.prevCard()" id="study-prev-btn" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover disabled:opacity-40" title="Previous Card (← or Home)">
              <i class="fa-solid fa-chevron-left"></i>
            </button>
            <button type="button" onclick="App.nextCard()" id="study-next-btn" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover disabled:opacity-40" title="Next Card (→ or End)">
              <i class="fa-solid fa-chevron-right"></i>
            </button>
            <button onclick="App.navigate('dashboard')" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2.5 py-1 rounded-lg hover:bg-notion-hover dark:hover:bg-notion-darkHover ml-1">End Session</button>
          </div>
        </div>

        <div class="w-full h-1.5 bg-notion-border dark:bg-notion-darkBorder rounded-full overflow-hidden mb-6">
          <div id="study-progress-bar" class="h-full bg-zinc-900 dark:bg-zinc-100 transition-all duration-300" style="width: 0%"></div>
        </div>

        <div id="study-complete-state" class="hidden w-full text-center py-16 px-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/40 dark:bg-notion-darkSidebar/40">
          <div class="w-14 h-14 rounded-2xl bg-emerald-100 dark:bg-emerald-900/30 text-emerald-600 flex items-center justify-center mx-auto mb-4 text-2xl">
            <i class="fa-solid fa-check"></i>
          </div>
          <h3 class="text-xl font-bold mb-2">Session Complete!</h3>
          <p id="study-complete-desc" class="text-sm text-notion-muted max-w-md mx-auto mb-6">You have reviewed all due cards in this queue. Great job reinforcing your English vocabulary.</p>
          <div class="flex flex-wrap justify-center gap-3">
            <button onclick="App.navigate('dashboard')" class="px-5 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium">Back to Dashboard</button>
            <button id="study-practice-again-btn" onclick="App.practiceSelectedDeckAgain()" class="px-5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-medium">Practice Selected Deck Again</button>
          </div>
        </div>

        <!-- 3D Flashcard Stage -->
        <div id="flashcard-stage" class="w-full perspective-1000">
          <div id="flashcard-inner" onclick="App.flipCard()" class="relative w-full min-h-[540px] sm:min-h-[580px] transform-style-3d card-transition cursor-pointer select-none">
            
            <!-- FRONT -->
            <div id="flashcard-front-face" class="backface-hidden absolute inset-0 w-full h-full rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-sm p-6 sm:p-8 flex flex-col justify-between overflow-y-auto">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-semibold uppercase tracking-widest text-notion-muted">Prompt &bull; Recall Expression</span>
                <span class="text-xs text-notion-muted flex items-center gap-1.5">
                  <kbd class="px-1.5 py-0.5 text-[10px] rounded border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar">Space</kbd> to flip
                </span>
              </div>

              <div class="my-auto space-y-4 py-3">
                <div id="card-front-image-wrapper" class="w-full max-w-sm mx-auto flex items-center justify-center">
                  <div class="relative rounded-2xl overflow-hidden border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar aspect-4/3 w-full shadow-xs flex items-center justify-center">
                    <img id="card-front-image" src="" alt="Visual memory cue" class="w-auto h-auto max-w-full max-h-56 object-contain" />
                    <span id="card-front-image-badge" class="absolute bottom-2 right-2 text-[10px] font-semibold px-2 py-0.5 rounded-md backdrop-blur-md bg-black/70 text-white">
                      Default Doodle
                    </span>
                  </div>
                </div>

                <div>
                  <span class="text-xs font-semibold uppercase tracking-wider text-blue-600 dark:text-blue-400">Definition / Explanation</span>
                  <p id="card-front-explanation" class="text-base sm:text-lg font-medium text-notion-text dark:text-notion-darkText mt-1 leading-relaxed whitespace-pre-wrap"></p>
                </div>

                <div class="p-4 sm:p-5 rounded-2xl bg-notion-sidebar dark:bg-notion-darkSidebar border border-notion-border dark:border-notion-darkBorder">
                  <span class="block text-xs font-medium text-notion-muted mb-1.5">Complete the sentence</span>
                  <p id="card-front-blank" class="text-lg sm:text-xl font-semibold leading-snug tracking-tight whitespace-pre-wrap"></p>
                </div>

                <div onclick="event.stopPropagation()" class="space-y-1.5">
                  <label for="card-front-answer-input" class="block text-xs font-medium text-notion-muted">
                    Type your answer <span class="opacity-70">(Enter to check &bull; Shift+Enter for new line)</span>
                  </label>
                  <textarea
                    id="card-front-answer-input"
                    rows="1"
                    autocomplete="off"
                    spellcheck="false"
                    placeholder="Type the missing expression..."
                    oninput="this.style.height='auto';this.style.height=this.scrollHeight+'px';"
                    onkeydown="if (event.key === 'Enter' && !event.shiftKey) { event.preventDefault(); this.blur(); App.flipCard(); }"
                    class="w-full px-4 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-950 text-sm sm:text-base font-medium focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none overflow-hidden"
                  ></textarea>
                </div>
              </div>

              <div class="text-center pt-1">
                <span class="inline-flex items-center gap-2 text-xs font-medium text-notion-muted">
                  <i class="fa-solid fa-rotate"></i> Click card or press Space to reveal answer
                </span>
              </div>
            </div>

            <!-- BACK -->
            <div id="flashcard-back-face" class="backface-hidden rotate-y-180 absolute inset-0 w-full h-full rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-sm p-6 sm:p-8 flex flex-col justify-between overflow-y-auto">
              <div>
                <div class="flex items-start justify-between gap-4 pb-4 border-b border-notion-border dark:border-notion-darkBorder">
                  <div class="min-w-0 flex-1">
                    <span class="text-[11px] font-semibold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Target Expression</span>
                    <h3 id="card-back-word" class="text-2xl sm:text-3xl font-bold tracking-tight mt-1 whitespace-pre-wrap"></h3>
                    <div class="flex flex-wrap items-center gap-2.5 mt-2.5">
                      <button type="button" onclick="event.stopPropagation(); AIService.playPronunciation(App.currentCard(), 'en-US')" class="inline-flex items-center gap-2 px-2.5 py-1 rounded-lg bg-notion-sidebar dark:bg-notion-darkSidebar hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder">
                        <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-blue-100 text-blue-700 dark:bg-blue-900/50 dark:text-blue-300">US</span>
                        <span id="card-back-ipa-us" class="text-xs sm:text-sm font-mono"></span>
                        <i class="fa-solid fa-volume-high text-[11px] text-notion-muted"></i>
                      </button>
                      <button type="button" onclick="event.stopPropagation(); AIService.playPronunciation(App.currentCard(), 'en-GB')" class="inline-flex items-center gap-2 px-2.5 py-1 rounded-lg bg-notion-sidebar dark:bg-notion-darkSidebar hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder">
                        <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-rose-100 text-rose-700 dark:bg-rose-900/50 dark:text-rose-300">UK</span>
                        <span id="card-back-ipa-uk" class="text-xs sm:text-sm font-mono"></span>
                        <i class="fa-solid fa-volume-high text-[11px] text-notion-muted"></i>
                      </button>
                    </div>
                  </div>
                  <button onclick="event.stopPropagation(); App.openCardEditor(App.currentCard().id)" class="text-xs px-2.5 py-1.5 rounded-lg border border-notion-border dark:border-notion-darkBorder text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText shrink-0" title="Edit Card">
                    <i class="fa-solid fa-pen"></i>
                  </button>
                </div>

                <div id="card-back-user-feedback" class="hidden mt-4 px-4 py-2.5 rounded-xl border text-xs sm:text-sm flex items-center justify-between gap-3">
                  <div class="flex items-center gap-2 min-w-0">
                    <i id="card-back-feedback-icon" class="fa-solid fa-circle-check"></i>
                    <span class="text-notion-muted shrink-0">Your answer:</span>
                    <span id="card-back-user-typed" class="font-semibold truncate"></span>
                  </div>
                  <span id="card-back-feedback-badge" class="text-[11px] font-semibold px-2 py-0.5 rounded-md shrink-0"></span>
                </div>

                <div class="space-y-4 mt-5">
                  <div class="p-4 rounded-2xl bg-notion-sidebar/60 dark:bg-notion-darkSidebar/60 border border-notion-border dark:border-notion-darkBorder">
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-xs font-semibold uppercase tracking-wider text-blue-600 dark:text-blue-400">Definition / Explanation</span>
                      <div class="flex items-center gap-1.5">
                        <button type="button" onclick="event.stopPropagation(); AIService.playExplanationPronunciation(App.currentCard(), 'en-US')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to definition (US)">
                          <span class="font-bold text-blue-600 dark:text-blue-400">US</span>
                          <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                        </button>
                        <button type="button" onclick="event.stopPropagation(); AIService.playExplanationPronunciation(App.currentCard(), 'en-GB')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to definition (UK)">
                          <span class="font-bold text-rose-600 dark:text-rose-400">UK</span>
                          <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                        </button>
                      </div>
                    </div>
                    <p id="card-back-explanation" class="text-base sm:text-lg font-medium mt-1.5 leading-relaxed whitespace-pre-wrap"></p>
                  </div>
                  <div class="p-4 rounded-2xl bg-notion-sidebar/60 dark:bg-notion-darkSidebar/60 border border-notion-border dark:border-notion-darkBorder">
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-xs font-semibold uppercase tracking-wider text-notion-muted">Full Example Sentence</span>
                      <div class="flex items-center gap-1.5">
                        <button type="button" onclick="event.stopPropagation(); AIService.playSentencePronunciation(App.currentCard(), 'en-US')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to full sentence (US)">
                          <span class="font-bold text-blue-600 dark:text-blue-400">US</span>
                          <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                        </button>
                        <button type="button" onclick="event.stopPropagation(); AIService.playSentencePronunciation(App.currentCard(), 'en-GB')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to full sentence (UK)">
                          <span class="font-bold text-rose-600 dark:text-rose-400">UK</span>
                          <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                        </button>
                      </div>
                    </div>
                    <p id="card-back-full" class="text-base sm:text-lg font-medium leading-snug mt-1.5 whitespace-pre-wrap"></p>
                  </div>
                  <div id="card-back-note-wrapper" class="p-3.5 rounded-xl bg-amber-50/70 dark:bg-amber-950/30 border border-amber-200/60 dark:border-amber-800/40">
                    <span class="text-[11px] font-semibold uppercase tracking-wider text-amber-700 dark:text-amber-400">Usage Note</span>
                    <p id="card-back-note" class="text-xs sm:text-sm text-amber-900 dark:text-amber-200 mt-0.5 whitespace-pre-wrap"></p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div id="study-reveal-controls" class="w-full mt-6">
          <button onclick="App.flipCard()" class="w-full py-3.5 rounded-2xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 font-semibold text-sm shadow-sm hover:opacity-95 transition-all">
            Show Answer <span class="opacity-60 font-normal ml-1">(Space)</span>
          </button>
        </div>

        <div id="study-rating-controls" class="hidden w-full mt-6 grid grid-cols-4 gap-2.5 sm:gap-3">
          <button onclick="App.rateCard(1)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-red-200 dark:border-red-900/50 bg-red-50/70 dark:bg-red-950/30 hover:bg-red-100 text-red-700 dark:text-red-300 transition-colors">
            <span class="text-sm font-bold">Again</span>
            <span id="interval-label-1" class="text-[11px] opacity-80 mt-0.5">&lt; 1m</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">1 / Z</kbd>
          </button>
          <button onclick="App.rateCard(2)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-amber-200 dark:border-amber-900/50 bg-amber-50/70 dark:bg-amber-950/30 hover:bg-amber-100 text-amber-700 dark:text-amber-300 transition-colors">
            <span class="text-sm font-bold">Hard</span>
            <span id="interval-label-2" class="text-[11px] opacity-80 mt-0.5">12h</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">2 / X</kbd>
          </button>
          <button onclick="App.rateCard(3)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-emerald-200 dark:border-emerald-900/50 bg-emerald-50/70 dark:bg-emerald-950/30 hover:bg-emerald-100 text-emerald-700 dark:text-emerald-300 transition-colors">
            <span class="text-sm font-bold">Good</span>
            <span id="interval-label-3" class="text-[11px] opacity-80 mt-0.5">1d</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">3 / C</kbd>
          </button>
          <button onclick="App.rateCard(4)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-blue-200 dark:border-blue-900/50 bg-blue-50/70 dark:bg-blue-950/30 hover:bg-blue-100 text-blue-700 dark:text-blue-300 transition-colors">
            <span class="text-sm font-bold">Easy</span>
            <span id="interval-label-4" class="text-[11px] opacity-80 mt-0.5">4d</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">4 / V</kbd>
          </button>
        </div>
      </section>

      <!-- VIEW: FLASH CARD (AUTO-SYNCED WORD FRONT -> EXPLANATION & EXAMPLE BACK) -->
      <section id="view-flashcard" class="hidden flex-col items-center justify-center min-h-[75vh] max-w-2xl mx-auto">
        <div class="w-full flex flex-wrap items-center justify-between gap-2 mb-4">
          <div class="flex items-center gap-2">
            <select id="fc-deck-selector" onchange="App.handleReverseDeckChange(this.value)" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-notion-sidebar dark:bg-notion-darkSidebar border border-notion-border dark:border-notion-darkBorder focus:outline-none focus:ring-2 focus:ring-blue-500 max-w-[190px] truncate" title="Select deck for Flash Card practice">
              <option value="all">All Decks</option>
            </select>
            <span id="fc-progress-text" class="text-xs text-notion-muted font-medium">Card 1 of 1</span>
          </div>
          <div class="flex items-center gap-1.5">
            <button type="button" onclick="App.shuffleReverseFlashcards()" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2.5 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover" title="Shuffle Flash Cards">
              <i class="fa-solid fa-shuffle mr-1"></i> Shuffle
            </button>
            <button type="button" onclick="App.prevReverseCard()" id="fc-prev-btn" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover disabled:opacity-40" title="Previous Card (← or Home)">
              <i class="fa-solid fa-chevron-left"></i>
            </button>
            <button type="button" onclick="App.nextReverseCard()" id="fc-next-btn" class="text-xs text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText px-2 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover disabled:opacity-40" title="Next Card (→ or End)">
              <i class="fa-solid fa-chevron-right"></i>
            </button>
          </div>
        </div>

        <div class="w-full h-1.5 bg-notion-border dark:bg-notion-darkBorder rounded-full overflow-hidden mb-6">
          <div id="fc-progress-bar" class="h-full bg-emerald-600 dark:bg-emerald-400 transition-all duration-300" style="width: 0%"></div>
        </div>

        <div id="fc-empty-state" class="hidden w-full text-center py-16 px-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/40 dark:bg-notion-darkSidebar/40">
          <div class="w-14 h-14 rounded-2xl bg-zinc-200 dark:bg-zinc-800 text-notion-muted flex items-center justify-center mx-auto mb-4 text-2xl">
            <i class="fa-solid fa-clone"></i>
          </div>
          <h3 class="text-xl font-bold mb-2">No Flash Cards Available</h3>
          <p class="text-sm text-notion-muted max-w-md mx-auto mb-6">Add words or expressions in any deck to automatically generate flashcards here.</p>
          <button onclick="App.openCardEditor()" class="px-5 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium">Create First Card</button>
        </div>

        <!-- 3D Reverse Flashcard Stage -->
        <div id="fc-stage" class="w-full perspective-1000">
          <div id="fc-inner" onclick="App.flipReverseCard()" class="relative w-full min-h-[480px] sm:min-h-[520px] transform-style-3d card-transition cursor-pointer select-none">
            
            <!-- FRONT: ENGLISH WORD / EXPRESSION -->
            <div id="fc-front-face" class="backface-hidden absolute inset-0 w-full h-full rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-sm p-6 sm:p-8 flex flex-col justify-between overflow-y-auto">
              <div class="flex items-center justify-between">
                <span class="text-[11px] font-semibold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Word / Expression</span>
                <span class="text-xs text-notion-muted flex items-center gap-1.5">
                  <kbd class="px-1.5 py-0.5 text-[10px] rounded border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar">Space</kbd> to flip
                </span>
              </div>

              <div class="my-auto text-center space-y-5 py-6 px-2">
                <h3 id="fc-front-word" class="text-3xl sm:text-4xl font-bold tracking-tight leading-snug whitespace-pre-wrap"></h3>

                <div class="flex flex-wrap items-center justify-center gap-2.5">
                  <button type="button" onclick="event.stopPropagation(); AIService.playPronunciation(App.currentReverseCard(), 'en-US')" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-notion-sidebar dark:bg-notion-darkSidebar hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder">
                    <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-blue-100 text-blue-700 dark:bg-blue-900/50 dark:text-blue-300">US</span>
                    <span id="fc-front-ipa-us" class="text-xs sm:text-sm font-mono"></span>
                    <i class="fa-solid fa-volume-high text-[11px] text-notion-muted"></i>
                  </button>
                  <button type="button" onclick="event.stopPropagation(); AIService.playPronunciation(App.currentReverseCard(), 'en-GB')" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-notion-sidebar dark:bg-notion-darkSidebar hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder">
                    <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-rose-100 text-rose-700 dark:bg-rose-900/50 dark:text-rose-300">UK</span>
                    <span id="fc-front-ipa-uk" class="text-xs sm:text-sm font-mono"></span>
                    <i class="fa-solid fa-volume-high text-[11px] text-notion-muted"></i>
                  </button>
                </div>
              </div>

              <div class="text-center pt-1">
                <span class="inline-flex items-center gap-2 text-xs font-medium text-notion-muted">
                  <i class="fa-solid fa-rotate"></i> Click card or press Space to see explanation & example
                </span>
              </div>
            </div>

            <!-- BACK: EXPLANATION & FULL EXAMPLE SENTENCE -->
            <div id="fc-back-face" class="backface-hidden rotate-y-180 absolute inset-0 w-full h-full rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-sm p-6 sm:p-8 flex flex-col justify-between overflow-y-auto">
              <div class="space-y-4">
                <div class="flex items-start justify-between gap-4 pb-3 border-b border-notion-border dark:border-notion-darkBorder">
                  <div class="min-w-0 flex-1">
                    <span class="text-[11px] font-semibold uppercase tracking-widest text-notion-muted">Meaning & Context</span>
                    <h4 id="fc-back-word-mini" class="text-lg font-bold tracking-tight mt-0.5 whitespace-pre-wrap"></h4>
                  </div>
                  <button onclick="event.stopPropagation(); App.openCardEditor(App.currentReverseCard().id)" class="text-xs px-2.5 py-1.5 rounded-lg border border-notion-border dark:border-notion-darkBorder text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText shrink-0" title="Edit Card">
                    <i class="fa-solid fa-pen"></i>
                  </button>
                </div>

                <div class="p-4 rounded-2xl bg-notion-sidebar/60 dark:bg-notion-darkSidebar/60 border border-notion-border dark:border-notion-darkBorder">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-blue-600 dark:text-blue-400">Definition / Explanation</span>
                    <div class="flex items-center gap-1.5">
                      <button type="button" onclick="event.stopPropagation(); AIService.playExplanationPronunciation(App.currentReverseCard(), 'en-US')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to definition (US)">
                        <span class="font-bold text-blue-600 dark:text-blue-400">US</span>
                        <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                      </button>
                      <button type="button" onclick="event.stopPropagation(); AIService.playExplanationPronunciation(App.currentReverseCard(), 'en-GB')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to definition (UK)">
                        <span class="font-bold text-rose-600 dark:text-rose-400">UK</span>
                        <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                      </button>
                    </div>
                  </div>
                  <p id="fc-back-explanation" class="text-base sm:text-lg font-medium mt-1.5 leading-relaxed whitespace-pre-wrap"></p>
                </div>

                <div class="p-4 rounded-2xl bg-notion-sidebar/60 dark:bg-notion-darkSidebar/60 border border-notion-border dark:border-notion-darkBorder">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-notion-muted">Example Sentence</span>
                    <div class="flex items-center gap-1.5">
                      <button type="button" onclick="event.stopPropagation(); AIService.playSentencePronunciation(App.currentReverseCard(), 'en-US')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to example sentence (US)">
                        <span class="font-bold text-blue-600 dark:text-blue-400">US</span>
                        <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                      </button>
                      <button type="button" onclick="event.stopPropagation(); AIService.playSentencePronunciation(App.currentReverseCard(), 'en-GB')" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-[11px] font-medium transition-colors" title="Listen to example sentence (UK)">
                        <span class="font-bold text-rose-600 dark:text-rose-400">UK</span>
                        <i class="fa-solid fa-volume-high text-[10px] text-notion-muted"></i>
                      </button>
                    </div>
                  </div>
                  <p id="fc-back-full" class="text-base sm:text-lg font-medium leading-snug mt-1.5 whitespace-pre-wrap"></p>
                </div>

                <div id="fc-back-note-wrapper" class="p-3.5 rounded-xl bg-amber-50/70 dark:bg-amber-950/30 border border-amber-200/60 dark:border-amber-800/40">
                  <span class="text-[11px] font-semibold uppercase tracking-wider text-amber-700 dark:text-amber-400">Usage Note</span>
                  <p id="fc-back-note" class="text-xs sm:text-sm text-amber-900 dark:text-amber-200 mt-0.5 whitespace-pre-wrap"></p>
                </div>

                <div id="fc-back-image-wrapper" class="w-full max-w-xs mx-auto pt-1">
                  <div class="relative rounded-2xl overflow-hidden border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar aspect-4/3 w-full shadow-xs flex items-center justify-center">
                    <img id="fc-back-image" src="" alt="Visual cue" class="w-auto h-auto max-w-full max-h-48 object-contain" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div id="fc-reveal-controls" class="w-full mt-6 flex items-center gap-3">
          <button type="button" onclick="App.prevReverseCard()" class="px-4 py-3.5 rounded-2xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-semibold">
            <i class="fa-solid fa-arrow-left mr-1"></i> Prev
          </button>
          <button type="button" onclick="App.flipReverseCard()" class="flex-1 py-3.5 rounded-2xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 font-semibold text-sm shadow-sm hover:opacity-95 transition-all">
            Flip Card <span class="opacity-60 font-normal ml-1">(Space)</span>
          </button>
          <button type="button" onclick="App.nextReverseCard()" class="px-4 py-3.5 rounded-2xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-semibold">
            Next <i class="fa-solid fa-arrow-right ml-1"></i>
          </button>
        </div>

        <div id="fc-rating-controls" class="hidden w-full mt-6 grid grid-cols-4 gap-2.5 sm:gap-3">
          <button type="button" onclick="App.rateReverseCard(1)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-red-200 dark:border-red-900/50 bg-red-50/70 dark:bg-red-950/30 hover:bg-red-100 text-red-700 dark:text-red-300 transition-colors">
            <span class="text-sm font-bold">Again</span>
            <span id="fc-interval-label-1" class="text-[11px] opacity-80 mt-0.5">&lt; 1m</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">1 / Z</kbd>
          </button>
          <button type="button" onclick="App.rateReverseCard(2)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-amber-200 dark:border-amber-900/50 bg-amber-50/70 dark:bg-amber-950/30 hover:bg-amber-100 text-amber-700 dark:text-amber-300 transition-colors">
            <span class="text-sm font-bold">Hard</span>
            <span id="fc-interval-label-2" class="text-[11px] opacity-80 mt-0.5">1d</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">2 / X</kbd>
          </button>
          <button type="button" onclick="App.rateReverseCard(3)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-emerald-200 dark:border-emerald-900/50 bg-emerald-50/70 dark:bg-emerald-950/30 hover:bg-emerald-100 text-emerald-700 dark:text-emerald-300 transition-colors">
            <span class="text-sm font-bold">Good</span>
            <span id="fc-interval-label-3" class="text-[11px] opacity-80 mt-0.5">1d</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">3 / C</kbd>
          </button>
          <button type="button" onclick="App.rateReverseCard(4)" class="flex flex-col items-center justify-center py-3 px-2 rounded-2xl border border-blue-200 dark:border-blue-900/50 bg-blue-50/70 dark:bg-blue-950/30 hover:bg-blue-100 text-blue-700 dark:text-blue-300 transition-colors">
            <span class="text-sm font-bold">Easy</span>
            <span id="fc-interval-label-4" class="text-[11px] opacity-80 mt-0.5">4d</span>
            <kbd class="mt-1 text-[10px] opacity-60 font-mono">4 / V</kbd>
          </button>
        </div>
      </section>

      <!-- VIEW: DECKS & CARDS -->
      <section id="view-decks" class="hidden space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold tracking-tight">Decks & Cards</h2>
            <p class="text-sm text-notion-muted mt-1">Organize your English expressions and manage visual memory cues.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="App.replaceBackticksInDecks()" class="px-4 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-medium" title="Replace all backticks (`) with apostrophes (') across your decks and cards">
              <i class="fa-solid fa-quote-right mr-1.5"></i> Replace ` &rarr; '
            </button>
            <button onclick="App.promptCreateDeck()" class="px-4 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-medium">
              <i class="fa-solid fa-folder-plus mr-1.5"></i> New Deck
            </button>
            <button onclick="App.openBulkImport()" class="px-4 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm font-medium">
              <i class="fa-solid fa-file-import mr-1.5"></i> Import File
            </button>
            <button onclick="App.openCardEditor()" class="px-4 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium">
              <i class="fa-solid fa-plus mr-1.5"></i> New Card
            </button>
          </div>
        </div>

        <div id="deck-inline-form" class="hidden p-4 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar flex flex-col sm:flex-row gap-3 items-center">
          <input type="hidden" id="deck-edit-id" />
          <input type="text" id="deck-name-input" placeholder="Enter deck name (Shift+Enter for new line)..." class="flex-1 w-full px-3.5 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
          <div class="flex gap-2 w-full sm:w-auto justify-end">
            <button onclick="App.closeDeckForm()" class="px-3.5 py-2 rounded-xl text-sm text-notion-muted hover:bg-notion-hover dark:hover:bg-notion-darkHover">Cancel</button>
            <button onclick="App.saveDeck()" class="px-4 py-2 rounded-xl text-sm font-medium bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900">Save Deck</button>
          </div>
        </div>

        <div id="decks-management-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>

        <div class="pt-6 border-t border-notion-border dark:border-notion-darkBorder space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <h3 class="text-base font-semibold">Card Library <span id="library-count-label" class="text-xs font-normal text-notion-muted ml-1">(0 cards)</span></h3>
            <div class="flex flex-col sm:flex-row gap-2 sm:w-auto w-full">
              <select id="library-deck-filter" onchange="App.libraryPage = 1; App.renderCardLibrary()" class="px-3 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 text-sm focus:outline-none">
                <option value="all">All Decks</option>
              </select>
              <div class="relative">
                <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-xs text-notion-muted"></i>
                <input type="text" id="library-search-input" oninput="App.libraryPage = 1; App.renderCardLibrary()" placeholder="Search words..." class="w-full sm:w-64 pl-8 pr-3 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
              </div>
            </div>
          </div>
          <div id="card-library-list" class="space-y-3"></div>
          <div id="card-library-pagination" class="hidden pt-3 flex flex-wrap items-center justify-between gap-3"></div>
        </div>
      </section>

      <!-- VIEW: CREATE / EDIT CARD -->
      <section id="view-editor" class="hidden max-w-2xl mx-auto space-y-6">
        <div class="flex items-center justify-between">
          <div>
            <h2 id="editor-page-title" class="text-2xl font-bold tracking-tight">Create New Card</h2>
            <p class="text-sm text-notion-muted mt-1">Use <kbd class="px-1.5 py-0.5 rounded border border-notion-border dark:border-notion-darkBorder font-mono text-[10px]">Shift+Enter</kbd> for line breaks in any field &bull; Paste photos via <kbd class="px-1.5 py-0.5 rounded border border-notion-border dark:border-notion-darkBorder font-mono text-[10px]">Ctrl+V</kbd> / <kbd class="px-1.5 py-0.5 rounded border border-notion-border dark:border-notion-darkBorder font-mono text-[10px]">⌘V</kbd>.</p>
          </div>
          <button onclick="App.navigate('decks')" class="text-sm text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText">Cancel</button>
        </div>

        <form id="card-form" onsubmit="App.handleSaveCard(event)" class="space-y-5 p-6 sm:p-8 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-xs">
          <input type="hidden" id="form-card-id" />

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Select Deck</label>
              <select id="form-deck-select" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></select>
            </div>
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Or Create New Deck</label>
              <input type="text" id="form-new-deck-name" placeholder="Leave blank to use selected deck" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
          </div>

          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted">Word / Expression *</label>
              <button type="button" onclick="App.autoFillWithAIHook()" class="text-xs font-medium text-blue-600 dark:text-blue-400 hover:underline flex items-center gap-1">
                <i class="fa-solid fa-wand-magic-sparkles"></i> Auto-Fill Draft (US/UK IPA)
              </button>
            </div>
            <textarea id="form-word" rows="1" required placeholder="e.g., get to do something" oninput="App.autoResizeField(this)" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm font-medium focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none overflow-hidden"></textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">US IPA</label>
              <input type="text" id="form-ipa-us" placeholder="e.g., /ɡet tə duː ˈsʌmθɪŋ/" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm font-mono focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">UK IPA</label>
              <input type="text" id="form-ipa-uk" placeholder="e.g., /ɡet tə duː ˈsʌmθɪŋ/" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm font-mono focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">English Explanation *</label>
            <textarea id="form-explanation" rows="2" required placeholder="Clear definition in English only (Shift+Enter for new line)..." oninput="App.autoResizeField(this)" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
          </div>

          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Fill-in-the-Blank Sentence (Front) *</label>
            <textarea id="form-blank" rows="1" required placeholder="e.g., I finally _____ work with an international team." oninput="App.autoResizeField(this)" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none overflow-hidden"></textarea>
          </div>

          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Full Example Sentence (Back) *</label>
            <textarea id="form-full" rows="1" required placeholder="e.g., I finally got to work with an international team." oninput="App.autoResizeField(this)" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none overflow-hidden"></textarea>
          </div>

          <div>
            <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Usage Note (Optional)</label>
            <textarea id="form-note" rows="1" placeholder="e.g., Often used to express excitement or gratitude." oninput="App.autoResizeField(this)" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none overflow-hidden"></textarea>
          </div>

          <!-- Image Support Section -->
          <div class="pt-4 border-t border-notion-border dark:border-notion-darkBorder space-y-4">
            <div class="flex items-center justify-between">
              <div>
                <h4 class="text-sm font-semibold">Visual Memory Image (Original Resolution)</h4>
                <p class="text-xs text-notion-muted">Paste image (<kbd class="px-1.5 py-0.5 rounded border border-notion-border dark:border-notion-darkBorder font-mono text-[10px]">Ctrl+V</kbd>), upload a file, or enter a URL. Default uses a built-in minimal monochrome doodle.</p>
              </div>
              <button type="button" onclick="App.clearFormImage()" id="form-clear-img-btn" class="hidden text-xs text-red-600 hover:underline">Remove Custom Image</button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-medium text-notion-muted mb-1.5">Upload or Paste Image</label>
                <label class="flex items-center justify-center gap-2 px-3.5 py-2.5 rounded-xl border border-dashed border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-sm cursor-pointer transition-colors">
                  <i class="fa-solid fa-image text-notion-muted"></i>
                  <span id="form-file-label" class="truncate">Choose file or paste (Ctrl+V)...</span>
                  <input type="file" id="form-photo-upload" accept="image/*" class="hidden" onchange="App.handleImageUpload(event)" />
                </label>
              </div>
              <div>
                <label class="block text-xs font-medium text-notion-muted mb-1.5">Or Image URL</label>
                <input type="url" id="form-image-url" oninput="App.handleImageUrlInput(event)" placeholder="https://example.com/photo.jpg" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-notion-sidebar/60 dark:bg-notion-darkSidebar/60 border border-notion-border dark:border-notion-darkBorder flex flex-col sm:flex-row items-center gap-4">
              <div class="w-full sm:w-48 aspect-4/3 rounded-xl overflow-hidden bg-zinc-200 dark:bg-zinc-800 shrink-0 relative border border-notion-border dark:border-notion-darkBorder flex items-center justify-center">
                <img id="form-image-preview" src="" alt="Preview" class="w-auto h-auto max-w-full max-h-48 object-contain" />
              </div>
              <div class="flex-1 space-y-1.5 text-center sm:text-left">
                <span id="form-image-source-tag" class="inline-block text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-zinc-200 text-zinc-800 dark:bg-zinc-800 dark:text-zinc-200">Built-in Default Doodle (No External AI Connected)</span>
                <p id="form-image-status-desc" class="text-xs text-notion-muted leading-relaxed">No custom photo provided. Using a built-in monochrome hand-drawn situational doodle without text or captions.</p>
                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-3 pt-1">
                  <button type="button" onclick="App.previewGeneratedImage()" class="text-xs font-medium text-blue-600 dark:text-blue-400 hover:underline">
                    <i class="fa-solid fa-arrows-rotate mr-1"></i> Refresh Default Doodle
                  </button>
                  <span id="form-image-dimension-badge" class="text-[11px] font-mono text-notion-muted">Original Size preserved</span>
                </div>
              </div>
            </div>
          </div>

          <div class="pt-4 flex items-center justify-end gap-3">
            <button type="button" onclick="App.navigate('decks')" class="px-5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder text-sm font-medium hover:bg-notion-hover dark:hover:bg-notion-darkHover">Cancel</button>
            <button type="submit" class="px-6 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-semibold shadow-sm hover:opacity-90">Save Card</button>
          </div>
        </form>
      </section>

      <!-- VIEW: BULK IMPORT -->
      <section id="view-bulk" class="hidden max-w-3xl mx-auto space-y-6">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-2xl font-bold tracking-tight">Import Word List File</h2>
            <p class="text-sm text-notion-muted mt-1">Upload CSV, TSV, TXT, or JSON files to import vocabulary.</p>
          </div>
          <button onclick="App.navigate('decks')" class="text-sm text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText">Cancel</button>
        </div>

        <div class="p-6 sm:p-8 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 shadow-xs space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Destination Deck</label>
              <select id="bulk-deck-select" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none"></select>
            </div>
            <div>
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted mb-1.5">Or Create New Deck</label>
              <input type="text" id="bulk-new-deck-name" placeholder="e.g., Imported Vocabulary" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none" />
            </div>
          </div>

          <div>
            <label class="flex flex-col items-center justify-center gap-2 p-6 rounded-2xl border-2 border-dashed border-notion-border dark:border-notion-darkBorder hover:border-blue-500 bg-notion-sidebar/40 dark:bg-notion-darkSidebar/40 cursor-pointer transition-colors text-center">
              <div class="w-10 h-10 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center">
                <i class="fa-solid fa-cloud-arrow-up"></i>
              </div>
              <div class="text-sm font-semibold" id="bulk-file-name">Click to upload your word list file (.csv, .tsv, .txt, .json)</div>
              <input type="file" id="bulk-file-input" accept=".csv,.tsv,.txt,.json" class="hidden" onchange="App.handleBulkFileSelect(event)" />
            </label>
          </div>

          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label class="block text-xs font-semibold uppercase tracking-wider text-notion-muted">Or Paste Vocabulary List Directly</label>
              <button type="button" onclick="App.loadBulkSampleFormat()" class="text-xs font-medium text-blue-600 dark:text-blue-400 hover:underline">Insert Format Example</button>
            </div>
            <textarea id="bulk-raw-input" rows="6" oninput="App.parseBulkPreview()" placeholder="word | explanation | full example" class="w-full px-3.5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-xs sm:text-sm font-mono focus:outline-none"></textarea>
          </div>

          <div id="bulk-preview-wrapper" class="hidden space-y-3 pt-2 border-t border-notion-border dark:border-notion-darkBorder">
            <h4 class="text-sm font-semibold">Parsed Preview <span id="bulk-preview-count" class="text-xs font-normal text-blue-600 ml-1">(0 cards)</span></h4>
            <div class="max-h-64 overflow-y-auto rounded-2xl border border-notion-border dark:border-notion-darkBorder divide-y divide-notion-border dark:divide-notion-darkBorder" id="bulk-preview-list"></div>
          </div>

          <div class="pt-2 flex items-center justify-end gap-3">
            <button type="button" onclick="App.navigate('decks')" class="px-5 py-2.5 rounded-xl border border-notion-border dark:border-notion-darkBorder text-sm font-medium hover:bg-notion-hover dark:hover:bg-notion-darkHover">Cancel</button>
            <button type="button" id="bulk-import-submit-btn" onclick="App.commitBulkImport()" disabled class="px-6 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-semibold shadow-sm hover:opacity-90 disabled:opacity-40 disabled:cursor-not-allowed">Import Cards</button>
          </div>
        </div>
      </section>

      <!-- VIEW: STATISTICS -->
      <section id="view-stats" class="hidden space-y-8">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold tracking-tight">Learning Statistics</h2>
            <p class="text-sm text-notion-muted mt-1">Compare Study and Flash Card metrics, inspect rating counts per card, and click any word to practice.</p>
          </div>
          <div class="inline-flex rounded-xl border border-notion-border dark:border-notion-darkBorder p-1 bg-notion-sidebar dark:bg-notion-darkSidebar self-start">
            <button type="button" id="stats-tab-study" onclick="App.switchStatsMode('study')" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-colors bg-white dark:bg-zinc-900 shadow-xs">
              Study
            </button>
            <button type="button" id="stats-tab-flashcard" onclick="App.switchStatsMode('flashcard')" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-colors text-notion-muted">
              Flash Card
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <span class="text-xs font-medium uppercase tracking-wider text-notion-muted">Total Reviews</span>
            <div id="stat-total-reviews" class="text-3xl font-bold mt-2">0</div>
          </div>
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <span class="text-xs font-medium uppercase tracking-wider text-notion-muted">Currently Due</span>
            <div id="stat-due-cards" class="text-3xl font-bold mt-2">0</div>
          </div>
          <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar/50 dark:bg-notion-darkSidebar/50">
            <span class="text-xs font-medium uppercase tracking-wider text-notion-muted">Average Ease Factor</span>
            <div id="stat-avg-ease" class="text-3xl font-bold mt-2">2.50</div>
          </div>
        </div>

        <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900">
          <h3 id="stats-history-title" class="text-base font-semibold mb-1">Study History (Last 7 Days)</h3>
          <div id="stats-history-bars" class="grid grid-cols-7 gap-3 items-end h-40 pt-4"></div>
        </div>

        <div id="stats-rating-sections" class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Populated dynamically by renderStatsView() -->
        </div>
      </section>

      <!-- VIEW: TRASH & RECOVERY -->
      <section id="view-trash" class="hidden max-w-4xl mx-auto space-y-8">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold tracking-tight">Trash & Recovery</h2>
            <p class="text-sm text-notion-muted mt-1">Accidentally deleted decks, cards, and their original photos are safely held here for instant recovery.</p>
          </div>
          <div class="flex items-center gap-2">
            <button type="button" id="trash-restore-all-btn" onclick="App.restoreAllFromTrash()" class="px-4 py-2 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-semibold disabled:opacity-40">
              <i class="fa-solid fa-rotate-left mr-1.5"></i> Restore All
            </button>
            <button type="button" id="trash-empty-btn" onclick="App.confirmEmptyTrash()" class="px-4 py-2 rounded-xl border border-red-200 dark:border-red-900/50 text-red-600 dark:text-red-400 hover:bg-red-50 dark:hover:bg-red-950/30 text-xs font-semibold disabled:opacity-40">
              Empty Trash
            </button>
          </div>
        </div>

        <!-- Emergency Auto-Snapshot Banner -->
        <div id="safety-snapshot-card" class="hidden p-5 rounded-3xl border border-blue-200 dark:border-blue-900/60 bg-blue-50/70 dark:bg-blue-950/30 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div class="space-y-1">
            <div class="flex items-center gap-2">
              <span class="text-[11px] font-bold uppercase tracking-wider px-2 py-0.5 rounded bg-blue-100 text-blue-700 dark:bg-blue-900/60 dark:text-blue-300">Auto-Safety Snapshot</span>
              <span id="safety-snapshot-time" class="text-xs text-notion-muted font-mono"></span>
            </div>
            <p id="safety-snapshot-desc" class="text-xs sm:text-sm font-medium"></p>
          </div>
          <button type="button" onclick="App.restoreSafetySnapshot()" class="px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold shrink-0 shadow-xs">
            <i class="fa-solid fa-clock-rotate-left mr-1.5"></i> Restore Pre-Reset Workspace
          </button>
        </div>

        <!-- Deleted Decks -->
        <div class="space-y-3">
          <h3 class="text-base font-semibold">Deleted Decks <span id="trash-decks-count" class="text-xs font-normal text-notion-muted ml-1">(0)</span></h3>
          <div id="trash-decks-list" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>
        </div>

        <!-- Deleted Cards -->
        <div class="space-y-3 pt-4 border-t border-notion-border dark:border-notion-darkBorder">
          <h3 class="text-base font-semibold">Deleted Cards <span id="trash-cards-count" class="text-xs font-normal text-notion-muted ml-1">(0)</span></h3>
          <div id="trash-cards-list" class="space-y-3"></div>
        </div>
      </section>

      <!-- VIEW: SETTINGS -->
      <section id="view-settings" class="hidden max-w-3xl mx-auto space-y-8">
        <div>
          <h2 class="text-2xl font-bold tracking-tight">Settings</h2>
          <p class="text-sm text-notion-muted mt-1">Customize appearance, study limits, audio playback, keyboard shortcuts, and data management.</p>
        </div>

        <!-- Appearance & Visual Cues -->
        <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 space-y-5">
          <h3 class="text-base font-semibold">Appearance & Visuals</h3>
          
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="text-sm font-medium">Theme</div>
              <div class="text-xs text-notion-muted">Choose Light, Dark, or follow your OS System preference.</div>
            </div>
            <div class="inline-flex rounded-xl border border-notion-border dark:border-notion-darkBorder p-1 bg-notion-sidebar dark:bg-notion-darkSidebar">
              <button type="button" data-theme-opt="light" onclick="App.updateSetting('themeMode', 'light')" class="theme-opt-btn px-3 py-1.5 rounded-lg text-xs font-medium transition-colors">Light</button>
              <button type="button" data-theme-opt="dark" onclick="App.updateSetting('themeMode', 'dark')" class="theme-opt-btn px-3 py-1.5 rounded-lg text-xs font-medium transition-colors">Dark</button>
              <button type="button" data-theme-opt="system" onclick="App.updateSetting('themeMode', 'system')" class="theme-opt-btn px-3 py-1.5 rounded-lg text-xs font-medium transition-colors">System</button>
            </div>
          </div>

          <div class="flex items-center justify-between gap-4 pt-4 border-t border-notion-border dark:border-notion-darkBorder">
            <div>
              <div class="text-sm font-medium">Show Built-in Default Doodle When No Photo is Attached</div>
              <div class="text-xs text-notion-muted">No external AI image model is connected. Disable this to study text-only when a card has no custom photo or URL.</div>
            </div>
            <label class="relative inline-flex items-center cursor-pointer shrink-0">
              <input type="checkbox" id="setting-show-default-doodle" onchange="App.updateSetting('showDefaultDoodle', this.checked)" class="sr-only peer" />
              <div class="w-11 h-6 bg-zinc-300 dark:bg-zinc-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white dark:after:bg-zinc-900 after:rounded-full after:h-5 after:w-5 after:transition-all"></div>
            </label>
          </div>
        </div>

        <!-- Study Limits & Keyboard Shortcuts -->
        <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 space-y-5">
          <h3 class="text-base font-semibold">Study Queue & Shortcuts</h3>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="setting-daily-new-limit" class="block text-sm font-medium mb-1">Daily New Card Limit</label>
              <p class="text-xs text-notion-muted mb-2">Maximum unseen cards introduced per day.</p>
              <input type="number" id="setting-daily-new-limit" min="1" max="500" onchange="App.updateSetting('dailyNewLimit', Math.max(1, Number(this.value) || 20))" class="w-full px-3.5 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label for="setting-daily-review-limit" class="block text-sm font-medium mb-1">Daily Review Limit</label>
              <p class="text-xs text-notion-muted mb-2">Maximum total reviews allowed per day.</p>
              <input type="number" id="setting-daily-review-limit" min="1" max="2000" onchange="App.updateSetting('dailyReviewLimit', Math.max(1, Number(this.value) || 100))" class="w-full px-3.5 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
            </div>
          </div>

          <div class="flex items-center justify-between gap-4 pt-4 border-t border-notion-border dark:border-notion-darkBorder">
            <div>
              <div class="text-sm font-medium">Keyboard Shortcuts</div>
              <div class="text-xs text-notion-muted"><kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">Space</kbd> Flip &bull; <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">Z</kbd> Again, <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">X</kbd> Hard, <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">C</kbd> Good, <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">V</kbd> Easy &bull; <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">←</kbd>/<kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">→</kbd> Navigate &bull; <kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">↑</kbd>/<kbd class="px-1 py-0.5 rounded border border-notion-border font-mono text-[10px]">↓</kbd> Scroll</div>
            </div>
            <label class="relative inline-flex items-center cursor-pointer shrink-0">
              <input type="checkbox" id="setting-keyboard-shortcuts" onchange="App.updateSetting('keyboardShortcuts', this.checked)" class="sr-only peer" />
              <div class="w-11 h-6 bg-zinc-300 dark:bg-zinc-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white dark:after:bg-zinc-900 after:rounded-full after:h-5 after:w-5 after:transition-all"></div>
            </label>
          </div>
        </div>

        <!-- Pronunciation & Audio -->
        <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 space-y-5">
          <h3 class="text-base font-semibold">Pronunciation & Audio</h3>

          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="text-sm font-medium">Default TTS Accent</div>
              <div class="text-xs text-notion-muted">Preferred English accent for automatic pronunciation playback.</div>
            </div>
            <select id="setting-default-accent" onchange="App.updateSetting('defaultAccent', this.value)" class="px-3.5 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-notion-sidebar dark:bg-notion-darkSidebar text-sm focus:outline-none">
              <option value="en-US">American English (US)</option>
              <option value="en-GB">British English (UK)</option>
            </select>
          </div>

          <div class="flex items-center justify-between gap-4 pt-4 border-t border-notion-border dark:border-notion-darkBorder">
            <div>
              <div class="text-sm font-medium">Auto-play Pronunciation</div>
              <div class="text-xs text-notion-muted">Automatically speak the expression when revealing the back of a card.</div>
            </div>
            <label class="relative inline-flex items-center cursor-pointer shrink-0">
              <input type="checkbox" id="setting-autoplay-tts" onchange="App.updateSetting('autoPlayPronunciation', this.checked)" class="sr-only peer" />
              <div class="w-11 h-6 bg-zinc-300 dark:bg-zinc-700 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white dark:after:bg-zinc-900 after:rounded-full after:h-5 after:w-5 after:transition-all"></div>
            </label>
          </div>
        </div>

        <!-- Backup & Reset Management -->
        <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 space-y-5">
          <h3 class="text-base font-semibold">Backup & Data Reset</h3>

          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <div class="text-sm font-medium">Full Workspace Backup & Restore</div>
              <div class="text-xs text-notion-muted">Exports Decks, Cards, Review History, Settings, and IndexedDB Original Images into one JSON file with schema validation.</div>
            </div>
            <div class="flex items-center gap-2">
              <button type="button" onclick="App.exportJSON()" class="px-4 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-semibold">
                <i class="fa-solid fa-download mr-1.5"></i> Export Backup
              </button>
              <label class="px-4 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-semibold cursor-pointer">
                <i class="fa-solid fa-upload mr-1.5"></i> Import Backup
                <input type="file" accept=".json" class="hidden" onchange="App.importJSON(event)" />
              </label>
            </div>
          </div>

          <div class="pt-4 border-t border-notion-border dark:border-notion-darkBorder flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="text-sm font-medium text-amber-700 dark:text-amber-400">Reset Study Progress</div>
              <div class="text-xs text-notion-muted">Preserves all your decks, cards, explanations, and uploaded images. Resets review history, streak, and SRS intervals back to New.</div>
            </div>
            <button type="button" onclick="App.confirmResetStudyProgress()" class="px-4 py-2 rounded-xl border border-amber-300 dark:border-amber-800 bg-amber-50/70 dark:bg-amber-950/30 text-amber-800 dark:text-amber-300 hover:bg-amber-100 text-xs font-semibold shrink-0">
              Reset Study Progress
            </button>
          </div>

          <div class="pt-4 border-t border-notion-border dark:border-notion-darkBorder flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="text-sm font-medium text-red-600 dark:text-red-400">Delete All Data</div>
              <div class="text-xs text-notion-muted">Clears active workspace data. An automatic emergency recovery snapshot is saved beforehand in Trash & Recovery.</div>
            </div>
            <button type="button" onclick="App.confirmDeleteAllData()" class="px-4 py-2 rounded-xl border border-red-200 dark:border-red-900/50 bg-red-50/70 dark:bg-red-950/30 text-red-600 dark:text-red-400 hover:bg-red-100 text-xs font-semibold shrink-0">
              Delete All Data
            </button>
          </div>
        </div>
      </section>

    </main>
  </div>

  <!-- Application Logic -->
  <script>
    const StateDB = {
      dbName: 'LexiDeckStateStore',
      storeName: 'workspaceState',
      db: null,
      async init() {
        return new Promise((resolve) => {
          if (!window.indexedDB) { resolve(false); return; }
          const request = indexedDB.open(this.dbName, 1);
          request.onupgradeneeded = (e) => {
            const db = e.target.result;
            if (!db.objectStoreNames.contains(this.storeName)) db.createObjectStore(this.storeName);
          };
          request.onsuccess = (e) => { this.db = e.target.result; resolve(true); };
          request.onerror = () => resolve(false);
        });
      },
      async saveState(key, stateObj) {
        if (!this.db) return false;
        return new Promise((resolve) => {
          try {
            const tx = this.db.transaction(this.storeName, 'readwrite');
            tx.objectStore(this.storeName).put(stateObj, key);
            tx.oncomplete = () => resolve(true);
            tx.onerror = () => resolve(false);
          } catch (e) {
            resolve(false);
          }
        });
      },
      async loadState(key) {
        if (!this.db) return null;
        return new Promise((resolve) => {
          try {
            const tx = this.db.transaction(this.storeName, 'readonly');
            const req = tx.objectStore(this.storeName).get(key);
            req.onsuccess = () => resolve(req.result || null);
            req.onerror = () => resolve(null);
          } catch (e) {
            resolve(null);
          }
        });
      },
      async clearState(key) {
        if (!this.db) return;
        return new Promise((resolve) => {
          try {
            const tx = this.db.transaction(this.storeName, 'readwrite');
            tx.objectStore(this.storeName).delete(key);
            tx.oncomplete = () => resolve(true);
            tx.onerror = () => resolve(false);
          } catch (e) {
            resolve(false);
          }
        });
      }
    };

    const ImageDB = {
      dbName: 'LexiDeckImageStore',
      storeName: 'cardImages',
      db: null,
      async init() {
        return new Promise((resolve) => {
          if (!window.indexedDB) { resolve(false); return; }
          const request = indexedDB.open(this.dbName, 1);
          request.onupgradeneeded = (e) => {
            const db = e.target.result;
            if (!db.objectStoreNames.contains(this.storeName)) db.createObjectStore(this.storeName);
          };
          request.onsuccess = (e) => { this.db = e.target.result; resolve(true); };
          request.onerror = () => resolve(false);
        });
      },
      async saveImage(cardId, dataUrl) {
        if (!this.db) return;
        return new Promise((resolve, reject) => {
          const tx = this.db.transaction(this.storeName, 'readwrite');
          tx.objectStore(this.storeName).put(dataUrl, cardId);
          tx.oncomplete = () => resolve(true);
          tx.onerror = () => reject(false);
        });
      },
      async getImage(cardId) {
        if (!this.db) return null;
        return new Promise((resolve) => {
          const tx = this.db.transaction(this.storeName, 'readonly');
          const req = tx.objectStore(this.storeName).get(cardId);
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        });
      },
      async deleteImage(cardId) {
        if (!this.db) return;
        return new Promise((resolve) => {
          const tx = this.db.transaction(this.storeName, 'readwrite');
          tx.objectStore(this.storeName).delete(cardId);
          tx.oncomplete = () => resolve(true);
        });
      },
      async getAllImages() {
        if (!this.db) return {};
        return new Promise((resolve) => {
          const tx = this.db.transaction(this.storeName, 'readonly');
          const store = tx.objectStore(this.storeName);
          const result = {};
          const req = store.openCursor();
          req.onsuccess = (e) => {
            const cursor = e.target.result;
            if (cursor) {
              result[cursor.key] = cursor.value;
              cursor.continue();
            } else {
              resolve(result);
            }
          };
          req.onerror = () => resolve({});
        });
      },
      async clearAll() {
        if (!this.db) return;
        return new Promise((resolve) => {
          const tx = this.db.transaction(this.storeName, 'readwrite');
          tx.objectStore(this.storeName).clear();
          tx.oncomplete = () => resolve(true);
        });
      }
    };

    const AIService = {
      wordToPhonetic(token, accent = 'us') {
        const w = token.toLowerCase().replace(/^[^a-z']+|[^a-z']+$/g, '');
        if (!w) return '';
        const lex = {
          'a': ['ə', 'ə'], 'an': ['ən', 'ən'], 'the': ['ðə', 'ðə'], 'to': ['tə', 'tə'],
          'of': ['əv', 'ɒv'], 'in': ['ɪn', 'ɪn'], 'on': ['ɑːn', 'ɒn'], 'at': ['æt', 'æt'],
          'for': ['fər', 'fɔː'], 'with': ['wɪð', 'wɪð'], 'by': ['baɪ', 'baɪ'], 'from': ['frʌm', 'frɒm'],
          'as': ['æz', 'æz'], 'is': ['ɪz', 'ɪz'], 'are': ['ɑːr', 'ɑː'], 'was': ['wʌz', 'wɒz'],
          'were': ['wɜːr', 'wɜː'], 'be': ['biː', 'biː'], 'been': ['bɪn', 'bɪn'], 'being': ['ˈbiːɪŋ', 'ˈbiːɪŋ'],
          'have': ['hæv', 'hæv'], 'has': ['hæz', 'hæz'], 'had': ['hæd', 'hæd'],
          'do': ['duː', 'duː'], 'does': ['dʌz', 'dʌz'], 'did': ['dɪd', 'dɪd'], 'done': ['dʌn', 'dʌn'],
          'get': ['ɡet', 'ɡet'], 'got': ['ɡɑːt', 'ɡɒt'], 'something': ['ˈsʌmθɪŋ', 'ˈsʌmθɪŋ'],
          'someone': ['ˈsʌmwʌn', 'ˈsʌmwʌn'], 'somebody': ['ˈsʌmbədi', 'ˈsʌmbɒdi'],
          'opportunity': ['ˌɑːpərˈtuːnəti', 'ˌɒpəˈtjuːnəti'], 'chance': ['tʃæns', 'tʃɑːns'],
          'or': ['ɔːr', 'ɔː'], 'and': ['ænd', 'ænd'], 'but': ['bʌt', 'bʌt'], 'not': ['nɑːt', 'nɒt'],
          'you': ['juː', 'juː'], 'your': ['jʊr', 'jɔː'], 'we': ['wiː', 'wiː'], 'they': ['ðeɪ', 'ðeɪ'],
          'it': ['ɪt', 'ɪt'], 'its': ['ɪts', 'ɪts'], 'this': ['ðɪs', 'ðɪs'], 'that': ['ðæt', 'ðæt'],
          'people': ['ˈpiːpəl', 'ˈpiːpəl'], 'person': ['ˈpɜːrsən', 'ˈpɜːsən'],
          'time': ['taɪm', 'taɪm'], 'way': ['weɪ', 'weɪ'], 'work': ['wɜːrk', 'wɜːk'],
          'make': ['meɪk', 'meɪk'], 'take': ['teɪk', 'teɪk'], 'give': ['ɡɪv', 'ɡɪv'],
          'use': ['juːz', 'juːz'], 'used': ['juːzd', 'juːzd'], 'using': ['ˈjuːzɪŋ', 'ˈjuːzɪŋ'],
          'good': ['ɡʊd', 'ɡʊd'], 'bad': ['bæd', 'bæd'], 'new': ['nuː', 'njuː'],
          'important': ['ɪmˈpɔːrtənt', 'ɪmˈpɔːtənt'], 'different': ['ˈdɪfərənt', 'ˈdɪfərənt'],
          'situation': ['ˌsɪtʃuˈeɪʃən', 'ˌsɪtʃuˈeɪʃən'], 'action': ['ˈækʃən', 'ˈækʃən'],
          'feeling': ['ˈfiːlɪŋ', 'ˈfiːlɪŋ'], 'state': ['steɪt', 'steɪt'], 'quality': ['ˈkwɑːləti', 'ˈkwɒləti'],
          'fail': ['feɪl', 'feɪl'], 'appreciate': ['əˈpriːʃieɪt', 'əˈpriːʃieɪt'],
          'because': ['bɪˈkɔːz', 'bɪˈkɒz'], 'having': ['ˈhævɪŋ', 'ˈhævɪŋ'], 'them': ['ðem', 'ðem'],
          'easiest': ['ˈiːziəst', 'ˈiːziəst'], 'cheapest': ['ˈtʃiːpəst', 'ˈtʃiːpəst'],
          'often': ['ˈɔːfən', 'ˈɒfən'], 'sacrificing': ['ˈsækrɪfaɪsɪŋ', 'ˈsækrɪfaɪsɪŋ'],
          'shared': ['ʃerd', 'ʃeəd'], 'understanding': ['ˌʌndərˈstændɪŋ', 'ˌʌndəˈstændɪŋ'],
          'agreement': ['əˈɡriːmənt', 'əˈɡriːmənt'], 'about': ['əˈbaʊt', 'əˈbaʊt'],
          'offensive': ['əˈfensɪv', 'əˈfensɪv'], 'granted': ['ˈɡræntɪd', 'ˈɡrɑːntɪd'],
          'corners': ['ˈkɔːrnərz', 'ˈkɔːnəz'], 'same': ['seɪm', 'seɪm'], 'page': ['peɪdʒ', 'peɪdʒ'],
          'figure': ['ˈfɪɡjər', 'ˈfɪɡə'], 'out': ['aʊt', 'aʊt'], 'call': ['kɔːl', 'kɔːl'], 'day': ['deɪ', 'deɪ']
        };
        if (lex[w]) return lex[w][accent === 'uk' ? 1 : 0];

        let p = w
          .replace(/^kn/, 'n').replace(/^wr/, 'r').replace(/^ps/, 's').replace(/^ph/, 'f')
          .replace(/tion$/, 'ʃən').replace(/sion$/, 'ʒən').replace(/cious$/, 'ʃəs').replace(/tious$/, 'ʃəs')
          .replace(/ture$/, accent === 'uk' ? 'tʃə' : 'tʃər')
          .replace(/ough/g, 'ɔː').replace(/augh/g, 'ɔː').replace(/igh/g, 'aɪ')
          .replace(/ph/g, 'f').replace(/sh/g, 'ʃ').replace(/ch/g, 'tʃ').replace(/th/g, 'θ')
          .replace(/ng/g, 'ŋ').replace(/qu/g, 'kw').replace(/ck/g, 'k')
          .replace(/ee/g, 'iː').replace(/ea/g, 'iː').replace(/oo/g, 'uː').replace(/ou/g, 'aʊ').replace(/ow/g, 'aʊ')
          .replace(/ai/g, 'eɪ').replace(/ay/g, 'eɪ').replace(/oi/g, 'ɔɪ').replace(/oy/g, 'ɔɪ')
          .replace(/ar/g, accent === 'uk' ? 'ɑː' : 'ɑːr')
          .replace(/or/g, accent === 'uk' ? 'ɔː' : 'ɔːr')
          .replace(/er$/g, accent === 'uk' ? 'ə' : 'ər')
          .replace(/er/g, accent === 'uk' ? 'ɜː' : 'ɜːr')
          .replace(/ir/g, accent === 'uk' ? 'ɜː' : 'ɜːr')
          .replace(/ur/g, accent === 'uk' ? 'ɜː' : 'ɜːr')
          .replace(/c(?=[eiy])/g, 's').replace(/c/g, 'k')
          .replace(/g(?=[eiy])/g, 'dʒ')
          .replace(/y$/g, 'i').replace(/^y/g, 'j').replace(/y/g, 'ɪ')
          .replace(/x/g, 'ks').replace(/q/g, 'k')
          .replace(/e$/g, '')
          .replace(/a/g, 'æ').replace(/e/g, 'e').replace(/i/g, 'ɪ')
          .replace(/o/g, accent === 'uk' ? 'ɒ' : 'ɑː').replace(/u/g, 'ʌ')
          .replace(/(.)+/g, '$1');
        return p || w;
      },

      generateDictionaryIPA(word) {
        if (!word) return { us: '', uk: '' };
        const clean = word.replace(/`/g, "'").trim();
        const lower = clean.toLowerCase();
        const dictionary = {
          'get to do something': { us: '/ɡet tə duː ˈsʌmθɪŋ/', uk: '/ɡet tə duː ˈsʌmθɪŋ/' },
          'offensive': { us: '/əˈfensɪv/', uk: '/əˈfensɪv/' },
          'take for granted': { us: '/teɪk fər ˈɡræntɪd/', uk: '/teɪk fə ˈɡrɑːntɪd/' },
          'cut corners': { us: '/kʌt ˈkɔːrnərz/', uk: '/kʌt ˈkɔːnəz/' },
          'on the same page': { us: '/ɑːn ðə seɪm peɪdʒ/', uk: '/ɒn ðə seɪm peɪdʒ/' },
          'figure out': { us: '/ˈfɪɡjər aʊt/', uk: '/ˈfɪɡər aʊt/' },
          'call it a day': { us: '/kɔːl ɪt ə deɪ/', uk: '/kɔːl ɪt ə deɪ/' }
        };
        if (dictionary[lower]) return dictionary[lower];
        const tokens = clean.split(/\s+/).filter(Boolean);
        const usStr = tokens.map((t) => this.wordToPhonetic(t, 'us')).filter(Boolean).join(' ');
        const ukStr = tokens.map((t) => this.wordToPhonetic(t, 'uk')).filter(Boolean).join(' ');
        return { us: usStr ? `/${usStr}/` : '', uk: ukStr ? `/${ukStr}/` : '' };
      },

      async generateExplanation(word) {
        return `To use "${word}" accurately and naturally in an English context.`;
      },

      async generateExampleSentence(word) {
        return {
          blankSentence: `In everyday communication, people often _____ when discussing this situation.`,
          fullSentence: `In everyday communication, people often ${word} when discussing this situation.`
        };
      },

      selectVoiceForLocale(locale = 'en-US') {
        if (!('speechSynthesis' in window)) return null;
        const voices = window.speechSynthesis.getVoices() || [];
        if (voices.length === 0) return null;

        const targetLang = locale.toLowerCase();
        const exactMatches = voices.filter((v) => (v.lang || '').toLowerCase() === targetLang);

        if (targetLang === 'en-gb') {
          const ukNamed = exactMatches.find((v) => /uk|british|daniel|serena|kate|oliver|arthur|libby|sonia|ryan/i.test(v.name));
          if (ukNamed) return ukNamed;
          if (exactMatches.length > 0) return exactMatches[0];
          return voices.find((v) => /en[-_](gb|uk)/i.test(v.lang) || /british|united kingdom/i.test(v.name)) || null;
        }

        const usNamed = exactMatches.find((v) => /us|american|samantha|alex|aria|jenny|guy|david|zira|matthew/i.test(v.name));
        if (usNamed) return usNamed;
        if (exactMatches.length > 0) return exactMatches[0];
        return voices.find((v) => /en[-_]us/i.test(v.lang) || /united states|american/i.test(v.name)) || null;
      },

      speakTextWithLocale(text, locale = 'en-US', toastMessage = '') {
        if (!text || !('speechSynthesis' in window)) return;
        const cleanText = String(text).replace(/\s+/g, ' ').trim();
        if (!cleanText) return;

        const executeSpeak = () => {
          window.speechSynthesis.cancel();
          const utterance = new SpeechSynthesisUtterance(cleanText);
          utterance.lang = locale;
          const matchedVoice = this.selectVoiceForLocale(locale);
          if (matchedVoice) {
            utterance.voice = matchedVoice;
          }
          utterance.rate = 0.94;
          window.speechSynthesis.speak(utterance);
          if (toastMessage) App.showToast(toastMessage);
        };

        if (window.speechSynthesis.getVoices().length === 0) {
          window.speechSynthesis.onvoiceschanged = () => {
            window.speechSynthesis.onvoiceschanged = null;
            executeSpeak();
          };
          setTimeout(executeSpeak, 120);
        } else {
          executeSpeak();
        }
      },

      playPronunciation(card, locale = 'en-US') {
        if (!card) return;
        const label = locale === 'en-GB' ? 'UK' : 'US';
        this.speakTextWithLocale(card.word, locale, `Pronouncing "${card.word}" (${label})`);
      },

      playSentencePronunciation(card, locale = 'en-US') {
        if (!card || !card.fullSentence) return;
        const label = locale === 'en-GB' ? 'UK' : 'US';
        this.speakTextWithLocale(card.fullSentence, locale, `Reading example sentence (${label})`);
      },

      playExplanationPronunciation(card, locale = 'en-US') {
        if (!card || !card.explanation) return;
        const label = locale === 'en-GB' ? 'UK' : 'US';
        this.speakTextWithLocale(card.explanation, locale, `Reading definition (${label})`);
      },

      generateContextImage({ word, explanation, fullSentence }) {
        const text = `${word || ''} ${explanation || ''} ${fullSentence || ''}`.toLowerCase();
        let scene = '';

        if (/team|meeting|work|office|colleague|collaborat|page|project|discuss|communicate|talk/.test(text)) {
          scene = `
            <path d="M130 330 Q300 315 470 330" stroke="#18181B" stroke-width="3" fill="none" stroke-linecap="round"/>
            <circle cx="215" cy="195" r="24" stroke="#18181B" stroke-width="3" fill="none"/>
            <path d="M175 295 C175 245, 255 245, 255 295" stroke="#18181B" stroke-width="3" fill="none" stroke-linecap="round"/>
            <circle cx="385" cy="195" r="24" stroke="#18181B" stroke-width="3" fill="none"/>
            <path d="M345 295 C345 245, 425 245, 425 295" stroke="#18181B" stroke-width="3" fill="none" stroke-linecap="round"/>
            <path d="M265 150 C265 120, 335 120, 335 150 C335 172, 312 180, 300 180 L285 194 L288 178 C272 174, 265 164, 265 150 Z" stroke="#18181B" stroke-width="2.5" fill="none" stroke-linejoin="round"/>
          `;
        } else if (/time|late|early|clock|schedule|hurry|wait|day|deadline|moment/.test(text)) {
          scene = `
            <circle cx="300" cy="215" r="82" stroke="#18181B" stroke-width="3" fill="none"/>
            <circle cx="300" cy="215" r="72" stroke="#18181B" stroke-width="1.5" stroke-dasharray="4 6" fill="none"/>
            <path d="M300 215 L300 165 M300 215 L338 232" stroke="#18181B" stroke-width="3.5" stroke-linecap="round"/>
            <circle cx="300" cy="215" r="5" fill="#18181B"/>
            <path d="M270 120 L330 120 M300 120 L300 133" stroke="#18181B" stroke-width="3" stroke-linecap="round"/>
          `;
        } else if (/travel|trip|road|path|journey|move|go|opportunity|door|step/.test(text)) {
          scene = `
            <rect x="235" y="120" width="130" height="210" rx="6" stroke="#18181B" stroke-width="3" fill="none"/>
            <path d="M235 120 L315 142 L315 348 L235 330 Z" stroke="#18181B" stroke-width="2.5" fill="#FAFAFA"/>
            <circle cx="302" cy="238" r="4" fill="#18181B"/>
            <path d="M160 330 L440 330" stroke="#18181B" stroke-width="3" stroke-linecap="round"/>
            <path d="M385 170 L415 170 M403 158 L415 170 L403 182" stroke="#18181B" stroke-width="2.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
          `;
        } else {
          scene = `
            <path d="M170 290 L285 310 L285 170 L170 152 Z" stroke="#18181B" stroke-width="3" fill="none" stroke-linejoin="round"/>
            <path d="M430 290 L315 310 L315 170 L430 152 Z" stroke="#18181B" stroke-width="3" fill="none" stroke-linejoin="round"/>
            <path d="M285 170 Q300 180 315 170 M285 310 Q300 320 315 310" stroke="#18181B" stroke-width="2.5" fill="none"/>
            <path d="M195 190 L260 200 M195 220 L260 230 M195 250 L245 258" stroke="#18181B" stroke-width="2" stroke-linecap="round"/>
            <path d="M405 190 L340 200 M405 220 L340 230 M405 250 L355 258" stroke="#18181B" stroke-width="2" stroke-linecap="round"/>
          `;
        }

        const svg = `
          <svg xmlns="http://www.w3.org/2000/svg" width="600" height="450" viewBox="0 0 600 450">
            <rect width="600" height="450" fill="#FAFAFA" />
            <rect x="24" y="24" width="552" height="402" rx="18" fill="none" stroke="#E4E4E7" stroke-width="2" stroke-dasharray="8 6" />
            ${scene}
          </svg>`.trim();
        return `data:image/svg+xml;charset=utf-8,${encodeURIComponent(svg)}`;
      }
    };

    const SRSEngine = {
      calculateNextReview(card, rating) {
        const now = Date.now();
        const dayMs = 24 * 60 * 60 * 1000;
        let reviewCount = card.reviewCount || 0;
        let easeFactor = card.easeFactor || 2.5;
        let interval = card.interval || 0;

        if (rating === 1) {
          reviewCount = 0;
          interval = 0;
          easeFactor = Math.max(1.3, easeFactor - 0.2);
        } else if (rating === 2) {
          reviewCount += 1;
          interval = Math.max(1, Math.round((interval || 1) * 1.2));
          easeFactor = Math.max(1.3, easeFactor - 0.15);
        } else if (rating === 3) {
          reviewCount += 1;
          interval = reviewCount === 1 ? 1 : (reviewCount === 2 ? 4 : Math.round(interval * easeFactor));
        } else if (rating === 4) {
          reviewCount += 1;
          interval = reviewCount === 1 ? 4 : Math.round(Math.max(1, interval) * easeFactor * 1.3);
          easeFactor = Math.min(3.2, easeFactor + 0.15);
        }

        const nextReviewDate = rating === 1 ? now + 60 * 1000 : now + interval * dayMs;
        const labels = { 1: 'Again', 2: 'Hard', 3: 'Good', 4: 'Easy' };
        return { reviewCount, easeFactor: Number(easeFactor.toFixed(2)), interval, nextReviewDate, lastResult: labels[rating] };
      },
      previewIntervals(card) {
        return {
          1: '< 1m',
          2: `${this.calculateNextReview(card, 2).interval}d`,
          3: `${this.calculateNextReview(card, 3).interval}d`,
          4: `${this.calculateNextReview(card, 4).interval}d`
        };
      },
      calculateNextFlashcardReview(card, rating) {
        const mapped = {
          reviewCount: card.fcReviewCount || 0,
          easeFactor: card.fcEaseFactor || 2.5,
          interval: card.fcInterval || 0,
          nextReviewDate: card.fcNextReviewDate || card.createdAt || Date.now(),
          lastResult: card.fcLastResult || null
        };
        const res = this.calculateNextReview(mapped, rating);
        return {
          fcReviewCount: res.reviewCount,
          fcEaseFactor: res.easeFactor,
          fcInterval: res.interval,
          fcNextReviewDate: res.nextReviewDate,
          fcLastResult: res.lastResult
        };
      },
      previewFlashcardIntervals(card) {
        const res2 = this.calculateNextFlashcardReview(card, 2);
        const res3 = this.calculateNextFlashcardReview(card, 3);
        const res4 = this.calculateNextFlashcardReview(card, 4);
        return {
          1: '< 1m',
          2: `${res2.fcInterval}d`,
          3: `${res3.fcInterval}d`,
          4: `${res4.fcInterval}d`
        };
      }
    };

    const App = {
      STORAGE_KEY: 'lexideck_en_state_v1',
      SAFETY_SNAPSHOT_KEY: 'lexideck_safety_snapshot_v1',
      LEGACY_KEYS: ['lexideck_en_state_v2'],
      DEFAULT_SETTINGS: {
        themeMode: 'system',
        showDefaultDoodle: true,
        dailyNewLimit: 20,
        dailyReviewLimit: 100,
        keyboardShortcuts: true,
        defaultAccent: 'en-US',
        autoPlayPronunciation: false
      },
      state: {
        theme: 'light',
        decks: [],
        cards: [],
        trashDecks: [],
        trashCards: [],
        studyLogs: {},
        fcStudyLogs: {},
        newStudiedLogs: {},
        settings: {}
      },
      studyQueue: [],
      studyIndex: 0,
      isFlipped: false,
      activeDeckFilter: null,
      isPracticeAllSession: false,

      fcQueue: [],
      fcIndex: 0,
      fcIsFlipped: false,
      fcDeckFilter: null,

      libraryPage: 1,
      LIBRARY_PAGE_SIZE: 50,

      statsMode: 'study',
      statsSectionLimits: { again: 20, hard: 20, good: 20, easy: 20 },
      STATS_PAGE_STEP: 20,
      LOCAL_STORAGE_MAX_BYTES: 2 * 1024 * 1024,

      tempUploadedDataUrl: null,
      isComposingIME: false,
      pendingRestoreBundle: null,
      _saveTimer: null,

      async init() {
        await Promise.all([StateDB.init(), ImageDB.init()]);
        await this.loadState();
        this.replaceBackticksInDecks(true);
        this.applyTheme(this.state.settings?.themeMode || this.state.theme || 'system');
        this.bindSystemThemeWatcher();
        this.bindKeyboardShortcuts();
        this.bindClipboardPasteListener();
        this.bindShiftEnterLineBreakSupport();
        this.renderAll();
      },

      getTodayKey(dateObj = new Date()) {
        const year = dateObj.getFullYear();
        const month = String(dateObj.getMonth() + 1).padStart(2, '0');
        const day = String(dateObj.getDate()).padStart(2, '0');
        return `${year}-${month}-${day}`;
      },

      async loadState() {
        let parsed = await StateDB.loadState(this.STORAGE_KEY);

        if (!parsed) {
          let raw = localStorage.getItem(this.STORAGE_KEY);
          if (!raw) {
            for (const legacyKey of this.LEGACY_KEYS) {
              const legacyRaw = localStorage.getItem(legacyKey);
              if (legacyRaw) {
                raw = legacyRaw;
                break;
              }
            }
          }
          if (raw) {
            try {
              parsed = JSON.parse(raw);
              await StateDB.saveState(this.STORAGE_KEY, parsed);
            } catch (e) {}
          }
        }

        if (parsed && typeof parsed === 'object') {
          this.state = {
            ...this.state,
            ...parsed,
            trashDecks: Array.isArray(parsed.trashDecks) ? parsed.trashDecks : [],
            trashCards: Array.isArray(parsed.trashCards) ? parsed.trashCards : [],
            studyLogs: parsed.studyLogs || {},
            newStudiedLogs: parsed.newStudiedLogs || {},
            settings: { ...this.DEFAULT_SETTINGS, ...(parsed.settings || {}) }
          };
          if (!parsed.settings?.themeMode && parsed.theme) {
            this.state.settings.themeMode = parsed.theme;
          }
          return;
        }

        const now = Date.now();
        const defaultDeckId = 'deck-default';
        this.state.decks = [{ id: defaultDeckId, name: 'Workplace & Everyday English', createdAt: now }];
        this.state.trashDecks = [];
        this.state.trashCards = [];
        this.state.cards = [{
          id: 'card-sample-1',
          deckId: defaultDeckId,
          word: 'get to do something',
          ipaUS: '/ɡet tə duː ˈsʌmθɪŋ/',
          ipaUK: '/ɡet tə duː ˈsʌmθɪŋ/',
          explanation: 'To have the opportunity or chance to do something.',
          blankSentence: 'I finally _____ work with an international team.',
          fullSentence: 'I finally got to work with an international team.',
          usageNote: 'Often carries a positive tone of excitement or gratitude.',
          imageType: 'default-doodle',
          imageUrl: '',
          reviewCount: 0,
          easeFactor: 2.5,
          interval: 0,
          nextReviewDate: now,
          lastResult: null,
          createdAt: now
        }];
        this.state.settings = { ...this.DEFAULT_SETTINGS };
        await this.saveState(true);
      },

      async saveState(immediate = false) {
        this.updateDueBadge();
        this.updateTrashBadge();
        this.syncReverseFlashcardDeck();

        const persist = async () => {
          const savedToIDB = await StateDB.saveState(this.STORAGE_KEY, this.state);
          try {
            const serialized = JSON.stringify(this.state);
            if (serialized.length <= this.LOCAL_STORAGE_MAX_BYTES) {
              localStorage.setItem(this.STORAGE_KEY, serialized);
            } else if (savedToIDB) {
              localStorage.removeItem(this.STORAGE_KEY);
            }
          } catch (e) {
            if (savedToIDB) {
              try { localStorage.removeItem(this.STORAGE_KEY); } catch (_e) {}
            }
          }
        };

        if (immediate) {
          if (this._saveTimer) clearTimeout(this._saveTimer);
          await persist();
        } else {
          if (this._saveTimer) clearTimeout(this._saveTimer);
          this._saveTimer = setTimeout(persist, 150);
        }
      },

      /* ---------------- NAVIGATION & THEME ---------------- */
      navigate(viewName) {
        ['dashboard', 'study', 'flashcard', 'decks', 'editor', 'bulk', 'stats', 'trash', 'settings'].forEach((v) => {
          const el = document.getElementById(`view-${v}`);
          if (el) {
            el.classList.toggle('hidden', v !== viewName);
            if ((v === 'study' || v === 'flashcard') && v === viewName) el.classList.add('flex');
            else if (v === 'study' || v === 'flashcard') el.classList.remove('flex');
          }
        });

        document.querySelectorAll('.nav-btn').forEach((btn) => {
          const isMatch = btn.getAttribute('data-nav') === viewName;
          btn.classList.toggle('bg-notion-hover', isMatch);
          btn.classList.toggle('dark:bg-notion-darkHover', isMatch);
        });

        if (viewName === 'dashboard') this.renderDashboard();
        if (viewName === 'flashcard') this.renderReverseCard();
        if (viewName === 'decks') this.renderDecksView();
        if (viewName === 'stats') this.renderStatsView();
        if (viewName === 'trash') this.renderTrashView();
        if (viewName === 'settings') this.renderSettingsView();
      },

      toggleMobileMenu() {
        const sidebar = document.getElementById('sidebar');
        sidebar.classList.toggle('hidden');
        sidebar.classList.toggle('flex');
      },

      toggleTheme() {
        const current = this.state.settings.themeMode || 'system';
        const next = current === 'light' ? 'dark' : (current === 'dark' ? 'system' : 'light');
        this.updateSetting('themeMode', next);
      },

      applyTheme(themeMode) {
        this.state.settings.themeMode = themeMode;
        let effectiveDark = false;
        if (themeMode === 'dark') effectiveDark = true;
        else if (themeMode === 'light') effectiveDark = false;
        else effectiveDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;

        this.state.theme = effectiveDark ? 'dark' : 'light';
        document.documentElement.classList.toggle('dark', effectiveDark);
        document.documentElement.classList.toggle('light', !effectiveDark);

        const icon = themeMode === 'system'
          ? 'fa-solid fa-desktop'
          : (effectiveDark ? 'fa-solid fa-sun' : 'fa-solid fa-moon');
        const label = themeMode === 'system'
          ? 'System Theme'
          : (effectiveDark ? 'Dark Mode' : 'Light Mode');

        const deskIcon = document.getElementById('desktop-theme-icon');
        const mobIcon = document.getElementById('mobile-theme-icon');
        const deskLabel = document.getElementById('desktop-theme-label');
        if (deskIcon) deskIcon.className = icon;
        if (mobIcon) mobIcon.className = icon;
        if (deskLabel) deskLabel.textContent = label;
      },

      bindSystemThemeWatcher() {
        if (!window.matchMedia) return;
        window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', () => {
          if ((this.state.settings.themeMode || 'system') === 'system') {
            this.applyTheme('system');
          }
        });
      },

      /* ---------------- IMAGE RESOLUTION ---------------- */
      async resolveCardImage(card) {
        if (card.imageType === 'user-upload') {
          const blobData = await ImageDB.getImage(card.id);
          if (blobData) return { src: blobData, badge: 'User Photo (Original)', isCustom: true, hidden: false };
        }
        if (card.imageType === 'user-url' && card.imageUrl) {
          return { src: card.imageUrl, badge: 'User Image URL', isCustom: true, hidden: false };
        }
        if (this.state.settings.showDefaultDoodle === false) {
          return { src: '', badge: '', isCustom: false, hidden: true };
        }
        return {
          src: AIService.generateContextImage(card),
          badge: 'Built-in Default Doodle (No External AI)',
          isCustom: false,
          hidden: false
        };
      },

      /* ---------------- DASHBOARD ---------------- */
      renderAll() {
        this.updateDueBadge();
        this.syncReverseFlashcardDeck();
        this.renderDashboard();
      },

      getDueCards(deckId = null, applyLimits = true) {
        const now = Date.now();
        const todayKey = this.getTodayKey();
        const dueAll = this.state.cards.filter((c) => (!deckId || c.deckId === deckId) && c.nextReviewDate <= now);

        if (!applyLimits) return dueAll;

        const newLimit = Number(this.state.settings.dailyNewLimit ?? 20);
        const reviewLimit = Number(this.state.settings.dailyReviewLimit ?? 100);
        const newStudiedToday = Number(this.state.newStudiedLogs[todayKey] || 0);
        const totalStudiedToday = Number(this.state.studyLogs[todayKey] || 0);

        const remainingNewQuota = Math.max(0, newLimit - newStudiedToday);
        const remainingTotalQuota = Math.max(0, reviewLimit - totalStudiedToday);

        if (remainingTotalQuota === 0) return [];

        const newCards = dueAll.filter((c) => (c.reviewCount || 0) === 0).slice(0, remainingNewQuota);
        const reviewCards = dueAll.filter((c) => (c.reviewCount || 0) > 0);
        return [...newCards, ...reviewCards].slice(0, remainingTotalQuota);
      },

      calculateStreak() {
        const logs = this.state.studyLogs || {};
        let streak = 0;
        const d = new Date();
        const todayKey = this.getTodayKey(d);
        if (!logs[todayKey]) d.setDate(d.getDate() - 1);

        while (true) {
          const key = this.getTodayKey(d);
          if (logs[key] && logs[key] > 0) {
            streak++;
            d.setDate(d.getDate() - 1);
          } else {
            break;
          }
        }
        return streak;
      },

      updateDueBadge() {
        document.getElementById('nav-due-badge').textContent = this.getDueCards(null, true).length;
      },

      updateTrashBadge() {
        const badge = document.getElementById('nav-trash-badge');
        if (!badge) return;
        const count = (this.state.trashDecks?.length || 0) + (this.state.trashCards?.length || 0);
        badge.textContent = count;
        badge.classList.toggle('hidden', count === 0);
      },

      syncReverseFlashcardDeck() {
        const fcBadge = document.getElementById('nav-fc-badge');
        if (fcBadge) fcBadge.textContent = this.state.cards.length;

        const selector = document.getElementById('fc-deck-selector');
        if (selector) {
          selector.innerHTML = `<option value="all">All Decks (${this.state.cards.length})</option>` +
            this.state.decks.map((d) => {
              const count = this.state.cards.filter((c) => c.deckId === d.id).length;
              return `<option value="${d.id}">${this.escapeHtml(d.name)} (${count})</option>`;
            }).join('');
          if (this.fcDeckFilter && !this.state.decks.some((d) => d.id === this.fcDeckFilter)) {
            this.fcDeckFilter = null;
          }
          selector.value = this.fcDeckFilter || 'all';
        }

        const pool = this.state.cards.filter((c) => !this.fcDeckFilter || c.deckId === this.fcDeckFilter);
        const poolMap = new Map(pool.map((c) => [c.id, c]));

        if (this.fcQueue.length === 0) {
          this.fcQueue = [...pool];
          this.fcIndex = 0;
        } else {
          const updated = [];
          const seen = new Set();
          this.fcQueue.forEach((oldCard) => {
            const fresh = poolMap.get(oldCard.id);
            if (fresh) {
              updated.push(fresh);
              seen.add(fresh.id);
            }
          });
          pool.forEach((c) => {
            if (!seen.has(c.id)) updated.push(c);
          });
          this.fcQueue = updated;
          if (this.fcIndex >= this.fcQueue.length) {
            this.fcIndex = Math.max(0, this.fcQueue.length - 1);
          }
        }

        const fcView = document.getElementById('view-flashcard');
        if (fcView && !fcView.classList.contains('hidden')) {
          this.renderReverseCard();
        }
      },

      renderDashboard() {
        const dueToday = this.getDueCards(null, true).length;
        const newCardsCount = this.state.cards.filter((c) => (c.reviewCount || 0) === 0).length;
        const streak = this.calculateStreak();

        document.getElementById('dash-due-count').textContent = dueToday;
        document.getElementById('dash-new-count').textContent = newCardsCount;
        document.getElementById('dash-total-count').textContent = this.state.cards.length;
        document.getElementById('dash-streak-count').innerHTML = `${streak} <span class="text-base font-normal text-notion-muted">${streak === 1 ? 'day' : 'days'}</span>`;

        const deckContainer = document.getElementById('dash-deck-list');
        deckContainer.innerHTML = this.state.decks.map((deck) => {
          const cardsInDeck = this.state.cards.filter((c) => c.deckId === deck.id);
          const dueInDeck = this.getDueCards(deck.id, true).length;
          return `
            <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex items-center justify-between gap-3">
              <div class="min-w-0">
                <h4 class="font-semibold text-sm truncate whitespace-pre-wrap">${this.escapeHtml(deck.name)}</h4>
                <p class="text-xs text-notion-muted mt-1">${cardsInDeck.length} total &bull; <span class="text-blue-600 dark:text-blue-400 font-medium">${dueInDeck} due</span></p>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <button onclick="App.startReverseFlashcardSession('${deck.id}')" class="px-3 py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-medium" title="Word Front → Explanation Back">Flash Cards</button>
                <button onclick="App.startStudySession('${deck.id}')" class="px-3.5 py-2 rounded-xl bg-notion-sidebar dark:bg-notion-darkSidebar hover:bg-notion-hover dark:hover:bg-notion-darkHover border border-notion-border dark:border-notion-darkBorder text-xs font-semibold">Study</button>
              </div>
            </div>`;
        }).join('');
      },

      /* ---------------- STUDY SESSION ---------------- */
      shuffleCards(arr) {
        const copy = [...arr];
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [copy[i], copy[j]] = [copy[j], copy[i]];
        }
        return copy;
      },

      populateStudyDeckSelector() {
        const selector = document.getElementById('study-deck-selector');
        if (!selector) return;
        const totalDue = this.getDueCards(null, true).length;
        selector.innerHTML = `<option value="all">All Decks (${totalDue} due)</option>` +
          this.state.decks.map((d) => {
            const dueCount = this.getDueCards(d.id, true).length;
            return `<option value="${d.id}">${this.escapeHtml(d.name)} (${dueCount} due)</option>`;
          }).join('');
        selector.value = this.activeDeckFilter || 'all';
      },

      handleStudyDeckChange(val) {
        const selectedDeckId = val === 'all' ? null : val;
        this.startStudySession(selectedDeckId, false);
      },

      practiceSelectedDeckAgain() {
        this.startStudySession(this.activeDeckFilter, true);
      },

      startStudySession(deckId = null, practiceAll = false) {
        this.activeDeckFilter = deckId || null;
        this.isPracticeAllSession = Boolean(practiceAll);
        const pool = practiceAll
          ? this.state.cards.filter((c) => !this.activeDeckFilter || c.deckId === this.activeDeckFilter)
          : this.getDueCards(this.activeDeckFilter, true);

        this.studyQueue = [...pool];
        this.studyIndex = 0;
        this.isFlipped = false;

        this.populateStudyDeckSelector();
        this.navigate('study');
        this.renderStudyCard();
      },

      shuffleStudyCards() {
        if (this.studyQueue.length <= 1) {
          this.showToast('Not enough cards in the current queue to shuffle.');
          return;
        }
        const remaining = this.studyQueue.slice(this.studyIndex);
        const shuffledRemaining = this.shuffleCards(remaining);
        this.studyQueue = [...this.studyQueue.slice(0, this.studyIndex), ...shuffledRemaining];
        this.isFlipped = false;
        this.renderStudyCard();
        this.showToast('Remaining Study cards shuffled.');
      },

      currentCard() { return this.studyQueue[this.studyIndex] || null; },

      prevCard() {
        if (this.studyQueue.length === 0) return;
        if (this.studyIndex > 0) {
          this.studyIndex--;
          this.renderStudyCard();
        } else {
          this.showToast('Already at the first card.');
        }
      },

      nextCard() {
        if (this.studyQueue.length === 0) return;
        if (this.studyIndex < this.studyQueue.length - 1) {
          this.studyIndex++;
          this.renderStudyCard();
        } else {
          this.showToast('Already at the last card in this queue.');
        }
      },

      scrollActiveCardFace(deltaY) {
        const activeView = document.getElementById('view-flashcard')?.classList.contains('hidden') ? 'study' : 'flashcard';
        const faceId = activeView === 'flashcard'
          ? (this.fcIsFlipped ? 'fc-back-face' : 'fc-front-face')
          : (this.isFlipped ? 'flashcard-back-face' : 'flashcard-front-face');
        const faceEl = document.getElementById(faceId);
        if (faceEl) {
          faceEl.scrollBy({ top: deltaY, behavior: 'smooth' });
        }
      },

      async renderStudyCard() {
        const card = this.currentCard();
        const stage = document.getElementById('flashcard-stage');
        const completeState = document.getElementById('study-complete-state');
        const revealControls = document.getElementById('study-reveal-controls');
        const ratingControls = document.getElementById('study-rating-controls');
        const prevBtn = document.getElementById('study-prev-btn');
        const nextBtn = document.getElementById('study-next-btn');

        if (prevBtn) prevBtn.disabled = this.studyIndex <= 0 || this.studyQueue.length === 0;
        if (nextBtn) nextBtn.disabled = this.studyIndex >= this.studyQueue.length - 1 || this.studyQueue.length === 0;

        if (!card) {
          stage.classList.add('hidden');
          revealControls.classList.add('hidden');
          ratingControls.classList.add('hidden');
          completeState.classList.remove('hidden');
          document.getElementById('study-progress-bar').style.width = '100%';
          document.getElementById('study-progress-text').textContent = 'Completed';

          const activeDeckObj = this.state.decks.find((d) => d.id === this.activeDeckFilter);
          const completeDesc = document.getElementById('study-complete-desc');
          const practiceAgainBtn = document.getElementById('study-practice-again-btn');
          if (activeDeckObj) {
            completeDesc.textContent = `You have reviewed all due cards in "${activeDeckObj.name}".`;
            practiceAgainBtn.textContent = `Practice "${activeDeckObj.name}" Again`;
          } else {
            completeDesc.textContent = 'You have reviewed all due cards across all decks.';
            practiceAgainBtn.textContent = 'Practice All Cards Again';
          }
          return;
        }

        stage.classList.remove('hidden');
        completeState.classList.add('hidden');
        this.isFlipped = false;
        document.getElementById('flashcard-inner').classList.remove('rotate-y-180');
        revealControls.classList.remove('hidden');
        ratingControls.classList.add('hidden');

        const frontFace = document.getElementById('flashcard-front-face');
        const backFace = document.getElementById('flashcard-back-face');
        if (frontFace) frontFace.scrollTop = 0;
        if (backFace) backFace.scrollTop = 0;

        document.getElementById('study-progress-bar').style.width = `${Math.round((this.studyIndex / this.studyQueue.length) * 100)}%`;
        document.getElementById('study-progress-text').textContent = `Card ${this.studyIndex + 1} of ${this.studyQueue.length}`;

        document.getElementById('card-front-explanation').textContent = card.explanation;
        document.getElementById('card-front-blank').textContent = card.blankSentence;
        const answerInput = document.getElementById('card-front-answer-input');
        answerInput.value = '';
        answerInput.style.height = 'auto';
        if (document.activeElement === answerInput) answerInput.blur();
        document.getElementById('card-back-user-feedback').classList.add('hidden');

        const resolvedImg = await this.resolveCardImage(card);
        const imgWrapper = document.getElementById('card-front-image-wrapper');
        if (resolvedImg.hidden) {
          imgWrapper.classList.add('hidden');
        } else {
          imgWrapper.classList.remove('hidden');
          document.getElementById('card-front-image').src = resolvedImg.src;
          document.getElementById('card-front-image-badge').textContent = resolvedImg.badge;
        }

        const fallbackIPA = AIService.generateDictionaryIPA(card.word);
        document.getElementById('card-back-word').textContent = card.word;
        document.getElementById('card-back-ipa-us').textContent = card.ipaUS || fallbackIPA.us;
        document.getElementById('card-back-ipa-uk').textContent = card.ipaUK || fallbackIPA.uk;
        document.getElementById('card-back-explanation').textContent = card.explanation;
        document.getElementById('card-back-full').textContent = card.fullSentence;

        const noteWrapper = document.getElementById('card-back-note-wrapper');
        if (card.usageNote) {
          noteWrapper.classList.remove('hidden');
          document.getElementById('card-back-note').textContent = card.usageNote;
        } else {
          noteWrapper.classList.add('hidden');
        }

        const previews = SRSEngine.previewIntervals(card);
        document.getElementById('interval-label-1').textContent = previews[1];
        document.getElementById('interval-label-2').textContent = previews[2];
        document.getElementById('interval-label-3').textContent = previews[3];
        document.getElementById('interval-label-4').textContent = previews[4];
      },

      flipCard() {
        const card = this.currentCard();
        if (!card) return;
        this.isFlipped = !this.isFlipped;

        if (this.isFlipped) {
          const typedVal = document.getElementById('card-front-answer-input').value.trim();
          const feedbackBox = document.getElementById('card-back-user-feedback');
          if (typedVal) {
            const isExactMatch = typedVal.toLowerCase().replace(/\s+/g, ' ') === card.word.toLowerCase().replace(/\s+/g, ' ');
            feedbackBox.classList.remove('hidden');
            document.getElementById('card-back-user-typed').textContent = typedVal;
            const icon = document.getElementById('card-back-feedback-icon');
            const badge = document.getElementById('card-back-feedback-badge');
            if (isExactMatch) {
              feedbackBox.className = 'mt-4 px-4 py-2.5 rounded-xl border border-emerald-200 dark:border-emerald-800/60 bg-emerald-50/70 dark:bg-emerald-950/30 text-xs sm:text-sm flex items-center justify-between gap-3';
              icon.className = 'fa-solid fa-circle-check text-emerald-600';
              badge.textContent = 'Matched';
              badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50 dark:text-emerald-300 shrink-0';
            } else {
              feedbackBox.className = 'mt-4 px-4 py-2.5 rounded-xl border border-amber-200 dark:border-amber-800/60 bg-amber-50/70 dark:bg-amber-950/30 text-xs sm:text-sm flex items-center justify-between gap-3';
              icon.className = 'fa-solid fa-circle-info text-amber-600';
              badge.textContent = 'Compare Answer';
              badge.className = 'text-[11px] font-semibold px-2 py-0.5 rounded-md bg-amber-100 text-amber-700 dark:bg-amber-900/50 dark:text-amber-300 shrink-0';
            }
          } else {
            feedbackBox.classList.add('hidden');
          }

          if (this.state.settings.autoPlayPronunciation) {
            AIService.playPronunciation(card, this.state.settings.defaultAccent || 'en-US');
          }
        }

        document.getElementById('flashcard-inner').classList.toggle('rotate-y-180', this.isFlipped);
        document.getElementById('study-reveal-controls').classList.toggle('hidden', this.isFlipped);
        document.getElementById('study-rating-controls').classList.toggle('hidden', !this.isFlipped);
      },

      rateCard(rating) {
        const card = this.currentCard();
        if (!card || !this.isFlipped) return;

        const todayKey = this.getTodayKey();
        const wasNew = (card.reviewCount || 0) === 0;
        const updatedSRS = SRSEngine.calculateNextReview(card, rating);
        const ratingKeyMap = { 1: 'again', 2: 'hard', 3: 'good', 4: 'easy' };
        const rKey = ratingKeyMap[rating];
        const prevCounts = this.getCardRatingCounts(card, 'study');
        const nextCounts = { ...prevCounts, [rKey]: (prevCounts[rKey] || 0) + 1 };

        const idx = this.state.cards.findIndex((c) => c.id === card.id);
        if (idx !== -1) {
          this.state.cards[idx] = {
            ...this.state.cards[idx],
            ...updatedSRS,
            studyRatingCounts: nextCounts
          };
        }

        this.state.studyLogs[todayKey] = (this.state.studyLogs[todayKey] || 0) + 1;
        if (wasNew && rating > 1) {
          this.state.newStudiedLogs[todayKey] = (this.state.newStudiedLogs[todayKey] || 0) + 1;
        }

        this.saveState();
        this.populateStudyDeckSelector();
        if (rating === 1 && idx !== -1) this.studyQueue.push(this.state.cards[idx]);
        this.studyIndex++;
        this.renderStudyCard();
      },

      /* ---------------- REVERSE FLASH CARD MODE (WORD -> EXPLANATION & EXAMPLE) ---------------- */
      startReverseFlashcardSession(deckId = null) {
        this.fcDeckFilter = deckId || null;
        const pool = this.state.cards.filter((c) => !this.fcDeckFilter || c.deckId === this.fcDeckFilter);
        this.fcQueue = [...pool];
        this.fcIndex = 0;
        this.fcIsFlipped = false;

        this.syncReverseFlashcardDeck();
        this.navigate('flashcard');
        this.renderReverseCard();
      },

      rateReverseCard(rating) {
        const card = this.currentReverseCard();
        if (!card || !this.fcIsFlipped) return;

        const todayKey = this.getTodayKey();
        const updatedFcSRS = SRSEngine.calculateNextFlashcardReview(card, rating);
        const ratingKeyMap = { 1: 'again', 2: 'hard', 3: 'good', 4: 'easy' };
        const rKey = ratingKeyMap[rating];
        const prevCounts = this.getCardRatingCounts(card, 'flashcard');
        const nextCounts = { ...prevCounts, [rKey]: (prevCounts[rKey] || 0) + 1 };

        const idx = this.state.cards.findIndex((c) => c.id === card.id);
        if (idx !== -1) {
          this.state.cards[idx] = {
            ...this.state.cards[idx],
            ...updatedFcSRS,
            fcRatingCounts: nextCounts
          };
        }

        if (!this.state.fcStudyLogs) this.state.fcStudyLogs = {};
        this.state.fcStudyLogs[todayKey] = (this.state.fcStudyLogs[todayKey] || 0) + 1;

        this.saveState();
        if (rating === 1 && idx !== -1) {
          this.fcQueue.push(this.state.cards[idx]);
        }
        if (this.fcIndex < this.fcQueue.length - 1) {
          this.fcIndex++;
          this.renderReverseCard();
        } else {
          this.fcIndex = 0;
          this.renderReverseCard();
          this.showToast('Flash Card session completed.');
        }
      },

      currentReverseCard() {
        return this.fcQueue[this.fcIndex] || null;
      },

      handleReverseDeckChange(val) {
        const selectedDeckId = val === 'all' ? null : val;
        this.startReverseFlashcardSession(selectedDeckId);
      },

      shuffleReverseFlashcards() {
        if (this.fcQueue.length <= 1) return;
        this.fcQueue = this.shuffleCards(this.fcQueue);
        this.fcIndex = 0;
        this.fcIsFlipped = false;
        this.renderReverseCard();
        this.showToast('Flash Cards shuffled.');
      },

      prevReverseCard() {
        if (this.fcQueue.length === 0) return;
        if (this.fcIndex > 0) {
          this.fcIndex--;
          this.renderReverseCard();
        } else {
          this.showToast('Already at the first flash card.');
        }
      },

      nextReverseCard() {
        if (this.fcQueue.length === 0) return;
        if (this.fcIndex < this.fcQueue.length - 1) {
          this.fcIndex++;
          this.renderReverseCard();
        } else {
          this.showToast('Already at the last flash card.');
        }
      },

      async renderReverseCard() {
        const card = this.currentReverseCard();
        const stage = document.getElementById('fc-stage');
        const emptyState = document.getElementById('fc-empty-state');
        const prevBtn = document.getElementById('fc-prev-btn');
        const nextBtn = document.getElementById('fc-next-btn');

        if (prevBtn) prevBtn.disabled = this.fcIndex <= 0 || this.fcQueue.length === 0;
        if (nextBtn) nextBtn.disabled = this.fcIndex >= this.fcQueue.length - 1 || this.fcQueue.length === 0;

        if (!card) {
          stage.classList.add('hidden');
          emptyState.classList.remove('hidden');
          document.getElementById('fc-progress-bar').style.width = '0%';
          document.getElementById('fc-progress-text').textContent = '0 cards';
          return;
        }

        stage.classList.remove('hidden');
        emptyState.classList.add('hidden');
        this.fcIsFlipped = false;
        document.getElementById('fc-inner').classList.remove('rotate-y-180');
        const fcRevealControls = document.getElementById('fc-reveal-controls');
        const fcRatingControls = document.getElementById('fc-rating-controls');
        if (fcRevealControls) fcRevealControls.classList.remove('hidden');
        if (fcRatingControls) fcRatingControls.classList.add('hidden');

        const fcPreviews = SRSEngine.previewFlashcardIntervals(card);
        if (document.getElementById('fc-interval-label-1')) document.getElementById('fc-interval-label-1').textContent = fcPreviews[1];
        if (document.getElementById('fc-interval-label-2')) document.getElementById('fc-interval-label-2').textContent = fcPreviews[2];
        if (document.getElementById('fc-interval-label-3')) document.getElementById('fc-interval-label-3').textContent = fcPreviews[3];
        if (document.getElementById('fc-interval-label-4')) document.getElementById('fc-interval-label-4').textContent = fcPreviews[4];

        const frontFace = document.getElementById('fc-front-face');
        const backFace = document.getElementById('fc-back-face');
        if (frontFace) frontFace.scrollTop = 0;
        if (backFace) backFace.scrollTop = 0;

        document.getElementById('fc-progress-bar').style.width = `${Math.round(((this.fcIndex + 1) / this.fcQueue.length) * 100)}%`;
        document.getElementById('fc-progress-text').textContent = `Card ${this.fcIndex + 1} of ${this.fcQueue.length}`;

        const fallbackIPA = AIService.generateDictionaryIPA(card.word);
        document.getElementById('fc-front-word').textContent = card.word;
        document.getElementById('fc-front-ipa-us').textContent = card.ipaUS || fallbackIPA.us;
        document.getElementById('fc-front-ipa-uk').textContent = card.ipaUK || fallbackIPA.uk;

        document.getElementById('fc-back-word-mini').textContent = card.word;
        document.getElementById('fc-back-explanation').textContent = card.explanation;
        document.getElementById('fc-back-full').textContent = card.fullSentence;

        const noteWrapper = document.getElementById('fc-back-note-wrapper');
        if (card.usageNote) {
          noteWrapper.classList.remove('hidden');
          document.getElementById('fc-back-note').textContent = card.usageNote;
        } else {
          noteWrapper.classList.add('hidden');
        }

        const resolvedImg = await this.resolveCardImage(card);
        const imgWrapper = document.getElementById('fc-back-image-wrapper');
        if (resolvedImg.hidden) {
          imgWrapper.classList.add('hidden');
        } else {
          imgWrapper.classList.remove('hidden');
          document.getElementById('fc-back-image').src = resolvedImg.src;
        }
      },

      flipReverseCard() {
        const card = this.currentReverseCard();
        if (!card) return;
        this.fcIsFlipped = !this.fcIsFlipped;
        document.getElementById('fc-inner').classList.toggle('rotate-y-180', this.fcIsFlipped);
        const fcRevealControls = document.getElementById('fc-reveal-controls');
        const fcRatingControls = document.getElementById('fc-rating-controls');
        if (fcRevealControls) fcRevealControls.classList.toggle('hidden', this.fcIsFlipped);
        if (fcRatingControls) fcRatingControls.classList.toggle('hidden', !this.fcIsFlipped);
      },

      /* ---------------- DECKS & CARD LIBRARY ---------------- */
      renderDecksView() {
        const grid = document.getElementById('decks-management-grid');
        grid.innerHTML = this.state.decks.map((deck) => {
          const cardsInDeck = this.state.cards.filter((c) => c.deckId === deck.id);
          const dueInDeck = this.getDueCards(deck.id, true).length;
          return `
            <div class="p-5 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex flex-col justify-between gap-4">
              <div class="flex items-start justify-between gap-2">
                <div class="min-w-0">
                  <h4 class="font-semibold text-base whitespace-pre-wrap">${this.escapeHtml(deck.name)}</h4>
                  <p class="text-xs text-notion-muted mt-1">${cardsInDeck.length} cards &bull; ${dueInDeck} due</p>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  <button onclick="App.promptRenameDeck('${deck.id}')" class="p-1.5 rounded-lg text-notion-muted hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs" title="Rename Deck">
                    <i class="fa-solid fa-pen"></i>
                  </button>
                  ${this.state.decks.length > 1 ? `
                    <button onclick="App.confirmDeleteDeck('${deck.id}')" class="p-1.5 rounded-lg text-red-500 hover:bg-red-50 dark:hover:bg-red-950/30 text-xs" title="Delete Deck">
                      <i class="fa-solid fa-trash"></i>
                    </button>` : ''}
                </div>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <button onclick="App.startStudySession('${deck.id}')" class="py-2 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-semibold">Study Deck</button>
                <button onclick="App.startReverseFlashcardSession('${deck.id}')" class="py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-semibold">Flash Cards</button>
              </div>
            </div>`;
        }).join('');

        const filterSelect = document.getElementById('library-deck-filter');
        const currentFilter = filterSelect.value || 'all';
        filterSelect.innerHTML = `<option value="all">All Decks</option>` +
          this.state.decks.map((d) => `<option value="${d.id}">${this.escapeHtml(d.name)}</option>`).join('');
        filterSelect.value = currentFilter;

        this.renderCardLibrary();
      },

      renderCardLibrary() {
        const list = document.getElementById('card-library-list');
        const paginationEl = document.getElementById('card-library-pagination');
        const deckFilter = document.getElementById('library-deck-filter').value;
        const query = (document.getElementById('library-search-input').value || '').trim().toLowerCase();

        const filtered = this.state.cards.filter((card) => {
          const matchesDeck = deckFilter === 'all' || card.deckId === deckFilter;
          const matchesQuery = !query ||
            card.word.toLowerCase().includes(query) ||
            card.explanation.toLowerCase().includes(query) ||
            card.fullSentence.toLowerCase().includes(query);
          return matchesDeck && matchesQuery;
        });

        document.getElementById('library-count-label').textContent = `(${filtered.length} card${filtered.length === 1 ? '' : 's'})`;

        if (filtered.length === 0) {
          list.innerHTML = `<div class="p-8 text-center text-sm text-notion-muted rounded-2xl border border-dashed border-notion-border dark:border-notion-darkBorder">No flashcards match your current filter.</div>`;
          if (paginationEl) {
            paginationEl.classList.add('hidden');
            paginationEl.innerHTML = '';
          }
          return;
        }

        const totalPages = Math.max(1, Math.ceil(filtered.length / this.LIBRARY_PAGE_SIZE));
        if (this.libraryPage > totalPages) this.libraryPage = totalPages;
        if (this.libraryPage < 1) this.libraryPage = 1;

        const startIdx = (this.libraryPage - 1) * this.LIBRARY_PAGE_SIZE;
        const endIdx = Math.min(startIdx + this.LIBRARY_PAGE_SIZE, filtered.length);
        const pageItems = filtered.slice(startIdx, endIdx);

        list.innerHTML = pageItems.map((card) => {
          const deck = this.state.decks.find((d) => d.id === card.deckId);
          return `
            <div class="p-4 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-semibold text-sm whitespace-pre-wrap">${this.escapeHtml(card.word)}</span>
                  <span class="text-[11px] px-2 py-0.5 rounded-md bg-notion-sidebar dark:bg-notion-darkSidebar text-notion-muted">${this.escapeHtml(deck ? deck.name : 'Deck')}</span>
                  ${card.imageType === 'user-upload' ? '<span class="text-[10px] font-medium px-2 py-0.5 rounded bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300">Photo Attached</span>' : ''}
                </div>
                <p class="text-xs text-notion-muted mt-1 whitespace-pre-wrap">${this.escapeHtml(card.explanation)}</p>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <button onclick="App.pastePhotoDirectlyToCard('${card.id}')" class="px-3 py-1.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-blue-50 dark:hover:bg-blue-950/30 text-blue-600 dark:text-blue-400 text-xs font-medium" title="Paste copied image from clipboard">
                  <i class="fa-solid fa-paste mr-1"></i> Paste Photo
                </button>
                <button onclick="App.openCardEditor('${card.id}')" class="px-3 py-1.5 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-medium">
                  Edit
                </button>
                <button onclick="App.confirmDeleteCard('${card.id}')" class="px-3 py-1.5 rounded-xl border border-red-200 dark:border-red-900/40 text-red-600 hover:bg-red-50 dark:hover:bg-red-950/30 text-xs font-medium">
                  Delete
                </button>
              </div>
            </div>
          `;
        }).join('');

        if (paginationEl) {
          if (totalPages <= 1) {
            paginationEl.classList.add('hidden');
            paginationEl.innerHTML = '';
          } else {
            paginationEl.classList.remove('hidden');

            const pagesToShow = new Set([1, totalPages]);
            for (let p = Math.max(1, this.libraryPage - 2); p <= Math.min(totalPages, this.libraryPage + 2); p++) {
              pagesToShow.add(p);
            }
            const sortedPages = Array.from(pagesToShow).sort((a, b) => a - b);

            const pageButtons = [];
            let prevPage = 0;
            for (const p of sortedPages) {
              if (prevPage && p - prevPage > 1) {
                pageButtons.push(`<span class="px-1.5 text-xs text-notion-muted select-none">...</span>`);
              }
              const isActive = p === this.libraryPage;
              pageButtons.push(`
                <button type="button" onclick="App.goToLibraryPage(${p})" class="min-w-[34px] h-8 px-2.5 rounded-xl text-xs font-semibold transition-colors ${isActive
                  ? 'bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 shadow-xs'
                  : 'border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover text-notion-text dark:text-notion-darkText'}">
                  ${p}
                </button>
              `);
              prevPage = p;
            }

            paginationEl.innerHTML = `
              <span class="text-xs text-notion-muted">Showing <strong class="font-semibold text-notion-text dark:text-notion-darkText">${startIdx + 1}–${endIdx}</strong> of ${filtered.length} cards</span>
              <div class="flex flex-wrap items-center gap-1.5">
                <button type="button" onclick="App.goToLibraryPage(${this.libraryPage - 1})" ${this.libraryPage <= 1 ? 'disabled' : ''} class="h-8 px-3 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-medium disabled:opacity-40 disabled:cursor-not-allowed">
                  <i class="fa-solid fa-chevron-left mr-1"></i> Prev
                </button>
                ${pageButtons.join('')}
                <button type="button" onclick="App.goToLibraryPage(${this.libraryPage + 1})" ${this.libraryPage >= totalPages ? 'disabled' : ''} class="h-8 px-3 rounded-xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-medium disabled:opacity-40 disabled:cursor-not-allowed">
                  Next <i class="fa-solid fa-chevron-right ml-1"></i>
                </button>
              </div>
            `;
          }
        }
      },

      goToLibraryPage(page) {
        this.libraryPage = page;
        this.renderCardLibrary();
        const libSection = document.getElementById('card-library-list');
        if (libSection) libSection.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      },

      async pastePhotoDirectlyToCard(cardId) {
        try {
          if (!navigator.clipboard || !navigator.clipboard.read) {
            this.showToast('Open card Edit and press Ctrl+V / ⌘V to paste photo.');
            return;
          }
          const clipboardItems = await navigator.clipboard.read();
          for (const item of clipboardItems) {
            const imgType = item.types.find((t) => t.startsWith('image/'));
            if (imgType) {
              const blob = await item.getType(imgType);
              const reader = new FileReader();
              reader.onload = async (e) => {
                const dataUrl = e.target.result;
                await ImageDB.saveImage(cardId, dataUrl);
                const idx = this.state.cards.findIndex((c) => c.id === cardId);
                if (idx !== -1) {
                  this.state.cards[idx].imageType = 'user-upload';
                  this.state.cards[idx].imageUrl = '';
                  this.saveState();
                  this.renderCardLibrary();
                  this.showToast('Original photo pasted and attached!');
                }
              };
              reader.readAsDataURL(blob);
              return;
            }
          }
          this.showToast('No image found in clipboard. Copy an image first!');
        } catch (err) {
          this.showToast('Clipboard blocked by browser. Click Edit and press Ctrl+V / ⌘V.');
        }
      },

      promptCreateDeck() {
        document.getElementById('deck-edit-id').value = '';
        document.getElementById('deck-name-input').value = '';
        document.getElementById('deck-inline-form').classList.remove('hidden');
        document.getElementById('deck-name-input').focus();
      },

      promptRenameDeck(deckId) {
        const deck = this.state.decks.find((d) => d.id === deckId);
        if (!deck) return;
        document.getElementById('deck-edit-id').value = deck.id;
        document.getElementById('deck-name-input').value = deck.name;
        document.getElementById('deck-inline-form').classList.remove('hidden');
        document.getElementById('deck-name-input').focus();
      },

      closeDeckForm() {
        document.getElementById('deck-inline-form').classList.add('hidden');
      },

      saveDeck() {
        const editId = document.getElementById('deck-edit-id').value;
        const name = this.normalizeBackticks(document.getElementById('deck-name-input').value.trim());
        if (!name) { this.showToast('Please enter a deck name.'); return; }

        if (editId) {
          const deck = this.state.decks.find((d) => d.id === editId);
          if (deck) deck.name = name;
          this.showToast('Deck renamed.');
        } else {
          this.state.decks.push({ id: `deck-${Date.now()}`, name, createdAt: Date.now() });
          this.showToast('New deck created.');
        }
        this.saveState();
        this.closeDeckForm();
        this.renderDecksView();
      },

      confirmDeleteDeck(deckId) {
        const deck = this.state.decks.find((d) => d.id === deckId);
        if (!deck) return;
        const cardsCount = this.state.cards.filter((c) => c.deckId === deckId).length;
        this.openConfirmModal(
          'Move Deck to Trash',
          `Move "${deck.name}" and its ${cardsCount} card(s) to Trash & Recovery? You can restore them anytime.`,
          () => {
            const now = Date.now();
            const movedCards = this.state.cards
              .filter((c) => c.deckId === deckId)
              .map((c) => ({ ...c, deletedAt: now, deletedWithDeckId: deckId, originalDeckName: deck.name }));

            this.state.trashDecks.unshift({ ...deck, deletedAt: now, cardCount: movedCards.length });
            this.state.trashCards.unshift(...movedCards);
            this.state.cards = this.state.cards.filter((c) => c.deckId !== deckId);
            this.state.decks = this.state.decks.filter((d) => d.id !== deckId);
            this.saveState();
            this.renderDecksView();
            this.showToast('Deck moved to Trash & Recovery.');
          }
        );
      },

      confirmDeleteCard(cardId) {
        const card = this.state.cards.find((c) => c.id === cardId);
        if (!card) return;
        const deck = this.state.decks.find((d) => d.id === card.deckId);
        this.openConfirmModal(
          'Move Card to Trash',
          `Move "${card.word}" to Trash & Recovery? Attached photos are preserved.`,
          () => {
            this.state.trashCards.unshift({
              ...card,
              deletedAt: Date.now(),
              deletedWithDeckId: null,
              originalDeckName: deck ? deck.name : 'Default Deck'
            });
            this.state.cards = this.state.cards.filter((c) => c.id !== cardId);
            this.saveState();
            this.renderDecksView();
            this.showToast('Card moved to Trash & Recovery.');
          }
        );
      },

      /* ---------------- TRASH & RECOVERY ---------------- */
      renderTrashView() {
        const trashDecks = this.state.trashDecks || [];
        const trashCards = this.state.trashCards || [];
        const hasItems = trashDecks.length > 0 || trashCards.length > 0;

        document.getElementById('trash-restore-all-btn').disabled = !hasItems;
        document.getElementById('trash-empty-btn').disabled = !hasItems;
        document.getElementById('trash-decks-count').textContent = `(${trashDecks.length})`;
        document.getElementById('trash-cards-count').textContent = `(${trashCards.length})`;

        // Check Emergency Safety Snapshot
        const snapshotCard = document.getElementById('safety-snapshot-card');
        try {
          const snapRaw = localStorage.getItem(this.SAFETY_SNAPSHOT_KEY);
          if (snapRaw) {
            const snap = JSON.parse(snapRaw);
            snapshotCard.classList.remove('hidden');
            document.getElementById('safety-snapshot-time').textContent = new Date(snap.savedAt).toLocaleString();
            document.getElementById('safety-snapshot-desc').textContent =
              `Saved before workspace reset: ${snap.decks?.length || 0} deck(s), ${snap.cards?.length || 0} card(s), and ${Object.keys(snap.images || {}).length} original photo(s).`;
          } else {
            snapshotCard.classList.add('hidden');
          }
        } catch (e) {
          snapshotCard.classList.add('hidden');
        }

        const decksListEl = document.getElementById('trash-decks-list');
        if (trashDecks.length === 0) {
          decksListEl.innerHTML = `<div class="col-span-full p-6 text-center text-xs text-notion-muted rounded-2xl border border-dashed border-notion-border dark:border-notion-darkBorder">No deleted decks in Trash.</div>`;
        } else {
          decksListEl.innerHTML = trashDecks.map((d) => {
            const linkedCards = trashCards.filter((c) => c.deletedWithDeckId === d.id).length;
            return `
              <div class="p-4 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex items-center justify-between gap-3">
                <div class="min-w-0">
                  <div class="font-semibold text-sm truncate">${this.escapeHtml(d.name)}</div>
                  <div class="text-xs text-notion-muted mt-0.5">${linkedCards} card(s) &bull; Deleted ${new Date(d.deletedAt).toLocaleDateString()}</div>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                  <button onclick="App.restoreDeckFromTrash('${d.id}')" class="px-3 py-1.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-semibold">Restore</button>
                  <button onclick="App.permanentlyDeleteDeckFromTrash('${d.id}')" class="p-1.5 rounded-xl text-red-500 hover:bg-red-50 dark:hover:bg-red-950/30 text-xs" title="Delete Permanently">
                    <i class="fa-solid fa-xmark"></i>
                  </button>
                </div>
              </div>
            `;
          }).join('');
        }

        const cardsListEl = document.getElementById('trash-cards-list');
        if (trashCards.length === 0) {
          cardsListEl.innerHTML = `<div class="p-6 text-center text-xs text-notion-muted rounded-2xl border border-dashed border-notion-border dark:border-notion-darkBorder">No deleted cards in Trash.</div>`;
        } else {
          cardsListEl.innerHTML = trashCards.map((c) => `
            <div class="p-4 rounded-2xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="font-semibold text-sm whitespace-pre-wrap">${this.escapeHtml(c.word)}</span>
                  <span class="text-[11px] px-2 py-0.5 rounded-md bg-notion-sidebar dark:bg-notion-darkSidebar text-notion-muted">From: ${this.escapeHtml(c.originalDeckName || 'Deck')}</span>
                  ${c.imageType === 'user-upload' ? '<span class="text-[10px] font-medium px-2 py-0.5 rounded bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300">Photo Preserved</span>' : ''}
                </div>
                <p class="text-xs text-notion-muted mt-1 whitespace-pre-wrap">${this.escapeHtml(c.explanation)}</p>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <button onclick="App.restoreCardFromTrash('${c.id}')" class="px-3 py-1.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-semibold">
                  <i class="fa-solid fa-rotate-left mr-1"></i> Restore
                </button>
                <button onclick="App.permanentlyDeleteCardFromTrash('${c.id}')" class="px-3 py-1.5 rounded-xl border border-red-200 dark:border-red-900/40 text-red-600 hover:bg-red-50 dark:hover:bg-red-950/30 text-xs font-medium">
                  Delete Forever
                </button>
              </div>
            </div>
          `).join('');
        }
      },

      restoreDeckFromTrash(deckId) {
        const deckIdx = this.state.trashDecks.findIndex((d) => d.id === deckId);
        if (deckIdx === -1) return;
        const [deckItem] = this.state.trashDecks.splice(deckIdx, 1);
        const { deletedAt, cardCount, ...cleanDeck } = deckItem;

        if (!this.state.decks.some((d) => d.id === cleanDeck.id)) {
          this.state.decks.push(cleanDeck);
        }

        const cardsToRestore = this.state.trashCards.filter((c) => c.deletedWithDeckId === deckId || c.deckId === deckId);
        this.state.trashCards = this.state.trashCards.filter((c) => c.deletedWithDeckId !== deckId && c.deckId !== deckId);

        cardsToRestore.forEach((c) => {
          const { deletedAt: _da, deletedWithDeckId: _dw, originalDeckName: _od, ...cleanCard } = c;
          cleanCard.deckId = cleanDeck.id;
          if (!this.state.cards.some((existing) => existing.id === cleanCard.id)) {
            this.state.cards.push(cleanCard);
          }
        });

        this.saveState();
        this.renderTrashView();
        this.showToast(`Restored deck "${cleanDeck.name}" with ${cardsToRestore.length} card(s)!`);
      },

      restoreCardFromTrash(cardId) {
        const idx = this.state.trashCards.findIndex((c) => c.id === cardId);
        if (idx === -1) return;
        const [cardItem] = this.state.trashCards.splice(idx, 1);
        const { deletedAt, deletedWithDeckId, originalDeckName, ...cleanCard } = cardItem;

        let targetDeck = this.state.decks.find((d) => d.id === cleanCard.deckId);
        if (!targetDeck && originalDeckName) {
          targetDeck = this.state.decks.find((d) => d.name.toLowerCase() === originalDeckName.toLowerCase());
        }
        if (!targetDeck) {
          const trashedDeckIdx = this.state.trashDecks.findIndex((d) => d.id === cleanCard.deckId);
          if (trashedDeckIdx !== -1) {
            const [restoredDeck] = this.state.trashDecks.splice(trashedDeckIdx, 1);
            const { deletedAt: _da, cardCount: _cc, ...cleanDeck } = restoredDeck;
            this.state.decks.push(cleanDeck);
            targetDeck = cleanDeck;
          } else {
            targetDeck = this.state.decks[0];
          }
        }

        cleanCard.deckId = targetDeck.id;
        if (!this.state.cards.some((existing) => existing.id === cleanCard.id)) {
          this.state.cards.push(cleanCard);
        }

        this.saveState();
        this.renderTrashView();
        this.showToast(`Restored "${cleanCard.word}" to "${targetDeck.name}"!`);
      },

      restoreAllFromTrash() {
        while (this.state.trashDecks.length > 0) {
          this.restoreDeckFromTrash(this.state.trashDecks[0].id);
        }

        while (this.state.trashCards.length > 0) {
          this.restoreCardFromTrash(this.state.trashCards[0].id);
        }

        this.showToast('All items restored from Trash!');
      },

      async permanentlyDeleteDeckFromTrash(deckId) {
        const cardsToPurge = this.state.trashCards.filter((c) => c.deletedWithDeckId === deckId || c.deckId === deckId);
        for (const c of cardsToPurge) await ImageDB.deleteImage(c.id);
        this.state.trashCards = this.state.trashCards.filter((c) => c.deletedWithDeckId !== deckId && c.deckId !== deckId);
        this.state.trashDecks = this.state.trashDecks.filter((d) => d.id !== deckId);
        this.saveState();
        this.renderTrashView();
        this.showToast('Deck permanently deleted.');
      },

      async permanentlyDeleteCardFromTrash(cardId) {
        await ImageDB.deleteImage(cardId);
        this.state.trashCards = this.state.trashCards.filter((c) => c.id !== cardId);
        this.saveState();
        this.renderTrashView();
        this.showToast('Card permanently deleted.');
      },

      confirmEmptyTrash() {
        this.openConfirmModal(
          'Empty Trash Permanently',
          'Permanently delete all decks, cards, and images currently in Trash? This cannot be undone.',
          async () => {
            for (const c of this.state.trashCards) {
              await ImageDB.deleteImage(c.id);
            }
            this.state.trashDecks = [];
            this.state.trashCards = [];
            this.saveState();
            this.renderTrashView();
            this.showToast('Trash emptied.');
          }
        );
      },

      async saveEmergencySafetySnapshot() {
        try {
          const allImages = await ImageDB.getAllImages();
          const snapshot = {
            savedAt: Date.now(),
            decks: JSON.parse(JSON.stringify(this.state.decks)),
            cards: JSON.parse(JSON.stringify(this.state.cards)),
            trashDecks: JSON.parse(JSON.stringify(this.state.trashDecks || [])),
            trashCards: JSON.parse(JSON.stringify(this.state.trashCards || [])),
            studyLogs: JSON.parse(JSON.stringify(this.state.studyLogs || {})),
            newStudiedLogs: JSON.parse(JSON.stringify(this.state.newStudiedLogs || {})),
            settings: JSON.parse(JSON.stringify(this.state.settings || {})),
            images: allImages
          };
          await StateDB.saveState(this.SAFETY_SNAPSHOT_KEY, snapshot);
          try {
            localStorage.setItem(this.SAFETY_SNAPSHOT_KEY, JSON.stringify(snapshot));
          } catch (_e) {}
        } catch (e) {}
      },

      async restoreSafetySnapshot() {
        try {
          let snap = await StateDB.loadState(this.SAFETY_SNAPSHOT_KEY);
          if (!snap) {
            const raw = localStorage.getItem(this.SAFETY_SNAPSHOT_KEY);
            if (raw) snap = JSON.parse(raw);
          }
          if (!snap) {
            this.showToast('No safety snapshot available.');
            return;
          }
          await ImageDB.clearAll();
          for (const [cardId, dataUrl] of Object.entries(snap.images || {})) {
            await ImageDB.saveImage(cardId, dataUrl);
          }
          this.state.decks = snap.decks || this.state.decks;
          this.state.cards = snap.cards || [];
          this.state.trashDecks = snap.trashDecks || [];
          this.state.trashCards = snap.trashCards || [];
          this.state.studyLogs = snap.studyLogs || {};
          this.state.newStudiedLogs = snap.newStudiedLogs || {};
          this.state.settings = { ...this.DEFAULT_SETTINGS, ...(snap.settings || {}) };

          await this.saveState(true);
          this.applyTheme(this.state.settings.themeMode || 'system');
          this.renderAll();
          this.navigate('dashboard');
          this.showToast('Pre-reset workspace & original images fully restored!');
        } catch (e) {
          this.showToast('Failed to restore safety snapshot.');
        }
      },

      /* ---------------- CREATE / EDIT CARD FORM ---------------- */
      autoResizeField(el) {
        if (!el) return;
        el.style.height = 'auto';
        el.style.height = `${el.scrollHeight}px`;
      },

      bindShiftEnterLineBreakSupport() {
        document.addEventListener('keydown', (e) => {
          if (e.key !== 'Enter' || !e.shiftKey) return;
          const target = e.target;
          if (!target) return;

          if (target.tagName === 'TEXTAREA') {
            e.stopPropagation();
            requestAnimationFrame(() => this.autoResizeField(target));
            return;
          }

          if (target.tagName === 'INPUT' && ['text', 'search', 'url'].includes(target.type)) {
            e.preventDefault();
            e.stopPropagation();
            const start = target.selectionStart ?? target.value.length;
            const end = target.selectionEnd ?? target.value.length;
            const newValue = target.value.slice(0, start) + '\n' + target.value.slice(end);

            const textarea = document.createElement('textarea');
            textarea.id = target.id;
            textarea.className = target.className + ' resize-none overflow-hidden';
            textarea.placeholder = target.placeholder || '';
            textarea.required = target.required;
            textarea.rows = 2;
            textarea.value = newValue;
            if (target.getAttribute('oninput')) {
              textarea.setAttribute('oninput', target.getAttribute('oninput'));
            }
            textarea.addEventListener('input', () => this.autoResizeField(textarea));

            target.replaceWith(textarea);
            textarea.focus();
            textarea.setSelectionRange(start + 1, start + 1);
            this.autoResizeField(textarea);
          }
        }, true);
      },

      async openCardEditor(cardId = null) {
        this.tempUploadedDataUrl = null;
        document.getElementById('form-photo-upload').value = '';
        document.getElementById('form-file-label').textContent = 'Choose file or paste (Ctrl+V)...';
        document.getElementById('form-new-deck-name').value = '';
        document.getElementById('form-image-dimension-badge').textContent = 'Original Size preserved';

        const deckSelect = document.getElementById('form-deck-select');
        deckSelect.innerHTML = this.state.decks.map((d) => `<option value="${d.id}">${this.escapeHtml(d.name)}</option>`).join('');

        if (cardId) {
          const card = this.state.cards.find((c) => c.id === cardId);
          if (!card) return;
          document.getElementById('editor-page-title').textContent = 'Edit Flashcard';
          document.getElementById('form-card-id').value = card.id;
          deckSelect.value = card.deckId;
          const fallbackIPA = AIService.generateDictionaryIPA(card.word);
          document.getElementById('form-word').value = card.word;
          document.getElementById('form-ipa-us').value = card.ipaUS || card.ipa || fallbackIPA.us;
          document.getElementById('form-ipa-uk').value = card.ipaUK || card.ipa || fallbackIPA.uk;
          document.getElementById('form-explanation').value = card.explanation;
          document.getElementById('form-blank').value = card.blankSentence;
          document.getElementById('form-full').value = card.fullSentence;
          document.getElementById('form-note').value = card.usageNote || '';
          document.getElementById('form-image-url').value = card.imageType === 'user-url' ? card.imageUrl : '';
          if (card.imageType === 'user-upload') {
            this.tempUploadedDataUrl = await ImageDB.getImage(card.id);
            document.getElementById('form-file-label').textContent = 'Attached photo (Original Resolution)';
          }
        } else {
          document.getElementById('editor-page-title').textContent = 'Create New Card';
          document.getElementById('form-card-id').value = '';
          document.getElementById('form-word').value = '';
          document.getElementById('form-ipa-us').value = '';
          document.getElementById('form-ipa-uk').value = '';
          document.getElementById('form-explanation').value = '';
          document.getElementById('form-blank').value = '';
          document.getElementById('form-full').value = '';
          document.getElementById('form-note').value = '';
          document.getElementById('form-image-url').value = '';
        }

        this.updateEditorImagePreview();
        this.navigate('editor');
        ['form-word', 'form-explanation', 'form-blank', 'form-full', 'form-note'].forEach((id) => {
          this.autoResizeField(document.getElementById(id));
        });
      },

      bindClipboardPasteListener() {
        window.addEventListener('paste', (e) => {
          const editorView = document.getElementById('view-editor');
          if (!editorView || editorView.classList.contains('hidden')) return;
          const items = e.clipboardData?.items;
          if (!items) return;
          for (const item of items) {
            if (item.type && item.type.startsWith('image/')) {
              const file = item.getAsFile();
              if (!file) continue;
              e.preventDefault();
              this.loadImageFileAtOriginalSize(file, 'Pasted clipboard image');
              this.showToast('Image pasted at original size!');
              break;
            }
          }
        });
      },

      loadImageFileAtOriginalSize(file, labelText) {
        const reader = new FileReader();
        reader.onload = (e) => {
          const dataUrl = e.target.result;
          const img = new Image();
          img.onload = () => {
            this.tempUploadedDataUrl = dataUrl;
            document.getElementById('form-file-label').textContent = labelText;
            document.getElementById('form-image-url').value = '';
            document.getElementById('form-image-dimension-badge').textContent = `Original: ${img.naturalWidth} × ${img.naturalHeight}px`;
            this.updateEditorImagePreview();
          };
          img.src = dataUrl;
        };
        reader.readAsDataURL(file);
      },

      handleImageUpload(event) {
        const file = event.target.files[0];
        if (file) this.loadImageFileAtOriginalSize(file, file.name);
      },

      handleImageUrlInput() {
        if (document.getElementById('form-image-url').value.trim()) {
          this.tempUploadedDataUrl = null;
          document.getElementById('form-photo-upload').value = '';
          document.getElementById('form-file-label').textContent = 'Choose file or paste (Ctrl+V)...';
        }
        this.updateEditorImagePreview();
      },

      clearFormImage() {
        this.tempUploadedDataUrl = null;
        document.getElementById('form-photo-upload').value = '';
        document.getElementById('form-file-label').textContent = 'Choose file or paste (Ctrl+V)...';
        document.getElementById('form-image-url').value = '';
        document.getElementById('form-image-dimension-badge').textContent = 'Original Size preserved';
        this.updateEditorImagePreview();
      },

      previewGeneratedImage() {
        this.clearFormImage();
        this.showToast('Refreshed built-in default doodle.');
      },

      updateEditorImagePreview() {
        const previewImg = document.getElementById('form-image-preview');
        const sourceTag = document.getElementById('form-image-source-tag');
        const statusDesc = document.getElementById('form-image-status-desc');
        const clearBtn = document.getElementById('form-clear-img-btn');
        const urlVal = document.getElementById('form-image-url').value.trim();

        if (this.tempUploadedDataUrl) {
          previewImg.src = this.tempUploadedDataUrl;
          sourceTag.textContent = 'User Photo (Original Resolution)';
          sourceTag.className = 'inline-block text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300';
          statusDesc.textContent = 'Your pasted or uploaded image is preserved at its original dimensions.';
          clearBtn.classList.remove('hidden');
        } else if (urlVal) {
          previewImg.src = urlVal;
          sourceTag.textContent = 'User Image URL';
          sourceTag.className = 'inline-block text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300';
          statusDesc.textContent = 'Your provided image URL will be displayed on this flashcard.';
          clearBtn.classList.remove('hidden');
        } else {
          previewImg.src = AIService.generateContextImage({
            word: document.getElementById('form-word').value,
            explanation: document.getElementById('form-explanation').value,
            fullSentence: document.getElementById('form-full').value
          });
          sourceTag.textContent = 'Built-in Default Doodle (No External AI Connected)';
          sourceTag.className = 'inline-block text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-zinc-200 text-zinc-800 dark:bg-zinc-800 dark:text-zinc-200';
          statusDesc.textContent = 'No custom photo provided. Using a built-in monochrome hand-drawn situational doodle without text or captions.';
          clearBtn.classList.add('hidden');
        }
      },

      async autoFillWithAIHook() {
        const word = document.getElementById('form-word').value.replace(/`/g, "'").trim();
        if (!word) { this.showToast('Enter a Word / Expression first.'); return; }
        document.getElementById('form-word').value = word;
        const dict = AIService.generateDictionaryIPA(word);
        document.getElementById('form-ipa-us').value = dict.us;
        document.getElementById('form-ipa-uk').value = dict.uk;
        this.updateEditorImagePreview();
        this.showToast('US & UK IPA pronunciation generated.');
      },

      autoFillExplanationIPA() {
        const exp = document.getElementById('form-explanation').value.replace(/`/g, "'").trim();
        if (!exp) { this.showToast('Enter an English Explanation / Definition first.'); return; }
        document.getElementById('form-explanation').value = exp;
        const dict = AIService.generateDictionaryIPA(exp);
        document.getElementById('form-exp-ipa-us').value = dict.us;
        document.getElementById('form-exp-ipa-uk').value = dict.uk;
        this.showToast('Definition US & UK IPA generated.');
      },

      normalizeBackticks(str) {
        return typeof str === 'string' ? str.replace(/`/g, "'") : str;
      },

      replaceBackticksInDecks(silent = false) {
        let changedCount = 0;
        this.state.decks = this.state.decks.map((d) => {
          const nextName = this.normalizeBackticks(d.name);
          if (nextName !== d.name) changedCount++;
          return { ...d, name: nextName };
        });
        this.state.cards = this.state.cards.map((c) => {
          const fields = ['word', 'explanation', 'blankSentence', 'fullSentence', 'usageNote', 'ipaUS', 'ipaUK', 'explanationIpaUS', 'explanationIpaUK'];
          let cardChanged = false;
          const updated = { ...c };
          fields.forEach((f) => {
            if (typeof updated[f] === 'string' && updated[f].includes('`')) {
              updated[f] = this.normalizeBackticks(updated[f]);
              cardChanged = true;
            }
          });
          if (cardChanged) changedCount++;
          return updated;
        });

        if (changedCount > 0) {
          this.saveState();
          this.renderAll();
          if (document.getElementById('view-decks') && !document.getElementById('view-decks').classList.contains('hidden')) {
            this.renderDecksView();
          }
          if (!silent) this.showToast(`Replaced backticks (\`) with apostrophes (') in ${changedCount} item(s).`);
        } else if (!silent) {
          this.showToast("No backticks (`) found — all cards already use apostrophes (').");
        }
        return changedCount;
      },

      async handleSaveCard(event) {
        event.preventDefault();
        const existingId = document.getElementById('form-card-id').value;
        const newDeckName = document.getElementById('form-new-deck-name').value.trim();
        let deckId = document.getElementById('form-deck-select').value;

        if (newDeckName) {
          const existingDeck = this.state.decks.find((d) => d.name.toLowerCase() === newDeckName.toLowerCase());
          if (existingDeck) {
            deckId = existingDeck.id;
          } else {
            deckId = `deck-${Date.now()}`;
            this.state.decks.push({ id: deckId, name: newDeckName, createdAt: Date.now() });
          }
        }

        const word = this.normalizeBackticks(document.getElementById('form-word').value.trim());
        const explanation = this.normalizeBackticks(document.getElementById('form-explanation').value.trim());
        const urlVal = document.getElementById('form-image-url').value.trim();
        const cardId = existingId || `card-${Date.now()}`;

        let imageType = 'default-doodle';
        let imageUrl = '';
        if (this.tempUploadedDataUrl) {
          imageType = 'user-upload';
          await ImageDB.saveImage(cardId, this.tempUploadedDataUrl);
        } else if (urlVal) {
          imageType = 'user-url';
          imageUrl = urlVal;
          await ImageDB.deleteImage(cardId);
        } else {
          await ImageDB.deleteImage(cardId);
        }

        const dictFallback = AIService.generateDictionaryIPA(word);
        const payload = {
          id: cardId,
          deckId,
          word,
          ipaUS: this.normalizeBackticks(document.getElementById('form-ipa-us').value.trim()) || dictFallback.us,
          ipaUK: this.normalizeBackticks(document.getElementById('form-ipa-uk').value.trim()) || dictFallback.uk,
          explanation,
          blankSentence: this.normalizeBackticks(document.getElementById('form-blank').value.trim()),
          fullSentence: this.normalizeBackticks(document.getElementById('form-full').value.trim()),
          usageNote: this.normalizeBackticks(document.getElementById('form-note').value.trim()),
          imageType,
          imageUrl,
          reviewCount: 0,
          easeFactor: 2.5,
          interval: 0,
          nextReviewDate: Date.now(),
          createdAt: Date.now()
        };

        if (existingId) {
          const idx = this.state.cards.findIndex((c) => c.id === existingId);
          if (idx !== -1) {
            this.state.cards[idx] = {
              ...this.state.cards[idx],
              ...payload,
              reviewCount: this.state.cards[idx].reviewCount,
              easeFactor: this.state.cards[idx].easeFactor,
              interval: this.state.cards[idx].interval,
              nextReviewDate: this.state.cards[idx].nextReviewDate,
              createdAt: this.state.cards[idx].createdAt
            };
          }
        } else {
          this.state.cards.push(payload);
        }

        this.saveState();
        this.showToast('Card saved successfully.');
        this.navigate('decks');
      },

      /* ---------------- BULK IMPORT ---------------- */
      openBulkImport() {
        const deckSelect = document.getElementById('bulk-deck-select');
        deckSelect.innerHTML = this.state.decks.map((d) => `<option value="${d.id}">${this.escapeHtml(d.name)}</option>`).join('');
        document.getElementById('bulk-new-deck-name').value = '';
        document.getElementById('bulk-raw-input').value = '';
        document.getElementById('bulk-file-input').value = '';
        document.getElementById('bulk-file-name').textContent = 'Click to upload your word list file (.csv, .tsv, .txt, .json)';
        document.getElementById('bulk-preview-wrapper').classList.add('hidden');
        document.getElementById('bulk-import-submit-btn').disabled = true;
        this.parsedBulkCards = [];
        this.navigate('bulk');
      },

      loadBulkSampleFormat() {
        document.getElementById('bulk-raw-input').value = [
          'take for granted | To fail to appreciate someone or something because you are used to having them. | We often take clean water for granted.',
          'cut corners | To do something in the easiest or cheapest way, often sacrificing quality. | The contractor cut corners to finish early.',
          'on the same page | Having a shared understanding or agreement about a situation. | Let us have a quick meeting to make sure everyone is on the same page.'
        ].join('\n');
        this.parseBulkPreview();
      },

      handleBulkFileSelect(event) {
        const file = event.target.files[0];
        if (!file) return;
        document.getElementById('bulk-file-name').textContent = file.name;
        const reader = new FileReader();
        reader.onload = (e) => {
          document.getElementById('bulk-raw-input').value = e.target.result;
          this.parseBulkPreview();
        };
        reader.readAsText(file);
      },

      parseBulkPreview() {
        const raw = document.getElementById('bulk-raw-input').value.trim();
        const wrapper = document.getElementById('bulk-preview-wrapper');
        const listEl = document.getElementById('bulk-preview-list');
        const countEl = document.getElementById('bulk-preview-count');
        const submitBtn = document.getElementById('bulk-import-submit-btn');

        if (!raw) {
          this.parsedBulkCards = [];
          wrapper.classList.add('hidden');
          submitBtn.disabled = true;
          return;
        }

        const parsed = [];
        if (raw.startsWith('[') || raw.startsWith('{')) {
          try {
            const jsonData = JSON.parse(raw);
            const arr = Array.isArray(jsonData) ? jsonData : (jsonData.cards || []);
            arr.forEach((item) => {
              if (item.word) {
                const dict = AIService.generateDictionaryIPA(item.word);
                parsed.push({
                  word: String(item.word).trim(),
                  ipaUS: item.ipaUS || dict.us,
                  ipaUK: item.ipaUK || dict.uk,
                  explanation: item.explanation || `To use "${item.word}" naturally in an English context.`,
                  fullSentence: item.fullSentence || `In everyday English, people often ${item.word}.`,
                  blankSentence: item.blankSentence || `In everyday English, people often _____.`,
                  usageNote: item.usageNote || ''
                });
              }
            });
          } catch (e) {}
        }

        if (parsed.length === 0) {
          const lines = raw.split(/\r?\n/).filter((l) => l.trim());
          lines.forEach((line) => {
            const delimiter = line.includes('|') ? '|' : (line.includes('\t') ? '\t' : ',');
            const parts = line.split(delimiter).map((p) => p.trim());
            const word = parts[0];
            if (!word || word.toLowerCase() === 'word') return;
            const dict = AIService.generateDictionaryIPA(word);
            const explanation = parts[1] || `To use "${word}" accurately in an English sentence.`;
            const fullSentence = parts[2] || `Speakers frequently ${word} in natural conversation.`;
            const escapedWord = word.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
            const blankSentence = parts[3] || (fullSentence.match(new RegExp(escapedWord, 'i'))
              ? fullSentence.replace(new RegExp(escapedWord, 'i'), '_____')
              : `Speakers frequently _____ in natural conversation.`);
            parsed.push({
              word,
              ipaUS: dict.us,
              ipaUK: dict.uk,
              explanation,
              fullSentence,
              blankSentence,
              usageNote: parts[4] || ''
            });
          });
        }

        this.parsedBulkCards = parsed;
        if (parsed.length === 0) {
          wrapper.classList.add('hidden');
          submitBtn.disabled = true;
          return;
        }

        wrapper.classList.remove('hidden');
        countEl.textContent = `(${parsed.length} card${parsed.length === 1 ? '' : 's'} ready)`;
        submitBtn.disabled = false;

        listEl.innerHTML = parsed.slice(0, 50).map((c) => `
          <div class="p-3 text-xs space-y-1 bg-white dark:bg-zinc-900">
            <div class="font-semibold text-sm">${this.escapeHtml(c.word)} <span class="font-mono text-notion-muted font-normal ml-1">${this.escapeHtml(c.ipaUS)}</span></div>
            <div class="text-notion-muted">${this.escapeHtml(c.explanation)}</div>
            <div class="italic text-notion-text/80 dark:text-notion-darkText/80">"${this.escapeHtml(c.fullSentence)}"</div>
          </div>
        `).join('');
      },

      commitBulkImport() {
        if (this.parsedBulkCards.length === 0) return;

        const newDeckName = document.getElementById('bulk-new-deck-name').value.trim();
        let deckId = document.getElementById('bulk-deck-select').value;

        if (newDeckName) {
          const existing = this.state.decks.find((d) => d.name.toLowerCase() === newDeckName.toLowerCase());
          if (existing) {
            deckId = existing.id;
          } else {
            deckId = `deck-${Date.now()}`;
            this.state.decks.push({ id: deckId, name: newDeckName, createdAt: Date.now() });
          }
        }

        const baseTime = Date.now();
        this.parsedBulkCards.forEach((item, idx) => {
          const normWord = this.normalizeBackticks(item.word);
          const normExp = this.normalizeBackticks(item.explanation);
          const expIpa = AIService.generateDictionaryIPA(normExp);
          this.state.cards.push({
            id: `card-${baseTime}-${idx}`,
            deckId,
            word: normWord,
            ipaUS: this.normalizeBackticks(item.ipaUS),
            ipaUK: this.normalizeBackticks(item.ipaUK),
            explanation: normExp,
            explanationIpaUS: expIpa.us,
            explanationIpaUK: expIpa.uk,
            blankSentence: this.normalizeBackticks(item.blankSentence),
            fullSentence: this.normalizeBackticks(item.fullSentence),
            usageNote: this.normalizeBackticks(item.usageNote),
            imageType: 'default-doodle',
            imageUrl: '',
            reviewCount: 0,
            easeFactor: 2.5,
            interval: 0,
            nextReviewDate: baseTime + idx,
            lastResult: null,
            createdAt: baseTime + idx
          });
        });

        const importedCount = this.parsedBulkCards.length;
        this.saveState();
        this.showToast(`Imported ${importedCount} flashcard${importedCount === 1 ? '' : 's'}!`);
        this.navigate('decks');
      },

      /* ---------------- STATISTICS & SETTINGS VIEWS ---------------- */
      switchStatsMode(mode) {
        this.statsMode = mode === 'flashcard' ? 'flashcard' : 'study';
        this.statsSectionLimits = { again: 20, hard: 20, good: 20, easy: 20 };
        this.renderStatsView();
      },

      expandStatsSection(ratingKey) {
        if (!this.statsSectionLimits[ratingKey]) {
          this.statsSectionLimits[ratingKey] = 20;
        }
        this.statsSectionLimits[ratingKey] += this.STATS_PAGE_STEP;
        this.renderStatsView();
      },

      practiceCardFromStats(cardId, mode = 'study') {
        const card = this.state.cards.find((c) => c.id === cardId);
        if (!card) {
          this.showToast('Card not found.');
          return;
        }
        if (mode === 'flashcard') {
          const sameDeckCards = this.state.cards.filter((c) => c.deckId === card.deckId);
          this.fcDeckFilter = card.deckId || null;
          this.fcQueue = [card, ...sameDeckCards.filter((c) => c.id !== card.id)];
          this.fcIndex = 0;
          this.fcIsFlipped = false;
          this.syncReverseFlashcardDeck();
          this.navigate('flashcard');
          this.renderReverseCard();
          this.showToast(`Practicing "${card.word}" in Flash Card mode.`);
        } else {
          const sameDeckCards = this.state.cards.filter((c) => c.deckId === card.deckId);
          this.activeDeckFilter = card.deckId || null;
          this.isPracticeAllSession = true;
          this.studyQueue = [card, ...sameDeckCards.filter((c) => c.id !== card.id)];
          this.studyIndex = 0;
          this.isFlipped = false;
          this.populateStudyDeckSelector();
          this.navigate('study');
          this.renderStudyCard();
          this.showToast(`Practicing "${card.word}" in Study mode.`);
        }
      },

      getCardRatingCounts(card, mode = 'study') {
        const prefix = mode === 'flashcard' ? 'fcRatingCounts' : 'studyRatingCounts';
        const rawCounts = card[prefix] || {};
        let again = Number(rawCounts.again || 0);
        let hard = Number(rawCounts.hard || 0);
        let good = Number(rawCounts.good || 0);
        let easy = Number(rawCounts.easy || 0);

        const lastRes = mode === 'flashcard' ? card.fcLastResult : card.lastResult;
        if (again === 0 && hard === 0 && good === 0 && easy === 0 && lastRes) {
          const key = String(lastRes).toLowerCase();
          if (key === 'again') again = 1;
          else if (key === 'hard') hard = 1;
          else if (key === 'good') good = 1;
          else if (key === 'easy') easy = 1;
        }
        return { again, hard, good, easy };
      },

      renderStatsView() {
        const isFlashcard = this.statsMode === 'flashcard';
        const studyTab = document.getElementById('stats-tab-study');
        const fcTab = document.getElementById('stats-tab-flashcard');

        if (studyTab && fcTab) {
          studyTab.className = `px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-colors ${!isFlashcard
            ? 'bg-white dark:bg-zinc-900 shadow-xs text-notion-text dark:text-notion-darkText'
            : 'text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText'}`;
          fcTab.className = `px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-colors ${isFlashcard
            ? 'bg-white dark:bg-zinc-900 shadow-xs text-notion-text dark:text-notion-darkText'
            : 'text-notion-muted hover:text-notion-text dark:hover:text-notion-darkText'}`;
        }

        const logsObj = isFlashcard ? (this.state.fcStudyLogs || {}) : (this.state.studyLogs || {});
        const totalReviews = Object.values(logsObj).reduce((acc, n) => acc + (Number(n) || 0), 0);

        const now = Date.now();
        const cards = this.state.cards;
        let dueCount = 0;
        let easeSum = 0;

        for (let i = 0; i < cards.length; i++) {
          const c = cards[i];
          const nextDate = isFlashcard ? (c.fcNextReviewDate ?? c.createdAt ?? now) : (c.nextReviewDate ?? now);
          if (nextDate <= now) dueCount++;
          const easeVal = isFlashcard ? (c.fcEaseFactor || 2.5) : (c.easeFactor || 2.5);
          easeSum += easeVal;
        }

        const avgEase = cards.length > 0 ? (easeSum / cards.length).toFixed(2) : '2.50';

        document.getElementById('stat-total-reviews').textContent = totalReviews;
        document.getElementById('stat-due-cards').textContent = dueCount;
        document.getElementById('stat-avg-ease').textContent = avgEase;

        const historyTitle = document.getElementById('stats-history-title');
        if (historyTitle) {
          historyTitle.textContent = isFlashcard ? 'Flash Card History (Last 7 Days)' : 'Study History (Last 7 Days)';
        }

        const barsEl = document.getElementById('stats-history-bars');
        const days = [];
        let maxCount = 1;
        for (let i = 6; i >= 0; i--) {
          const d = new Date();
          d.setDate(d.getDate() - i);
          const key = this.getTodayKey(d);
          const count = Number(logsObj[key] || 0);
          if (count > maxCount) maxCount = count;
          days.push({ label: d.toLocaleDateString('en-US', { weekday: 'short' }), count });
        }

        barsEl.innerHTML = days.map((day) => {
          const heightPct = Math.max(6, Math.round((day.count / maxCount) * 100));
          return `
            <div class="flex flex-col items-center gap-2 h-full justify-end">
              <span class="text-xs font-semibold text-notion-muted">${day.count}</span>
              <div class="w-full max-w-[40px] rounded-t-xl bg-zinc-900 dark:bg-zinc-100 transition-all" style="height: ${heightPct}%"></div>
              <span class="text-[11px] text-notion-muted">${day.label}</span>
            </div>
          `;
        }).join('');

        const sectionDefs = [
          { key: 'again', title: 'Again', badgeClass: 'bg-red-100 text-red-700 dark:bg-red-900/40 dark:text-red-300' },
          { key: 'hard', title: 'Hard', badgeClass: 'bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300' },
          { key: 'good', title: 'Good', badgeClass: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300' },
          { key: 'easy', title: 'Easy', badgeClass: 'bg-blue-100 text-blue-700 dark:bg-blue-900/40 dark:text-blue-300' }
        ];

        const activeMode = isFlashcard ? 'flashcard' : 'study';
        const sectionsContainer = document.getElementById('stats-rating-sections');

        sectionsContainer.innerHTML = sectionDefs.map((sec) => {
          const rankedItems = [];
          for (let i = 0; i < cards.length; i++) {
            const c = cards[i];
            const counts = this.getCardRatingCounts(c, activeMode);
            const countVal = counts[sec.key] || 0;
            if (countVal > 0) {
              rankedItems.push({ card: c, count: countVal });
            }
          }
          rankedItems.sort((a, b) => b.count - a.count);

          const limit = this.statsSectionLimits[sec.key] || 20;
          const visibleItems = rankedItems.slice(0, limit);
          const remainingCount = rankedItems.length - visibleItems.length;

          const itemsHtml = rankedItems.length === 0
            ? `<p class="py-4 text-xs text-notion-muted">No "${sec.title}" ratings recorded yet in ${isFlashcard ? 'Flash Card' : 'Study'} mode.</p>`
            : `<div class="divide-y divide-notion-border dark:divide-notion-darkBorder">` +
                visibleItems.map((entry, idx) => `
                  <div class="py-2.5 flex items-center justify-between gap-3">
                    <button type="button" onclick="App.practiceCardFromStats('${entry.card.id}', '${activeMode}')" class="min-w-0 flex-1 text-left group flex items-center gap-2.5 cursor-pointer">
                      <span class="text-xs font-mono text-notion-muted w-5 shrink-0">${idx + 1}.</span>
                      <span class="font-semibold text-sm group-hover:text-blue-600 dark:group-hover:text-blue-400 group-hover:underline truncate">${this.escapeHtml(entry.card.word)}</span>
                    </button>
                    <div class="flex items-center gap-2 shrink-0">
                      <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full ${sec.badgeClass}">(총 ${entry.count}번)</span>
                      <button type="button" onclick="App.practiceCardFromStats('${entry.card.id}', '${activeMode}')" class="px-2.5 py-1 rounded-lg border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-medium">
                        Study
                      </button>
                    </div>
                  </div>
                `).join('') +
              `</div>`;

          const loadMoreHtml = remainingCount > 0
            ? `<button type="button" onclick="App.expandStatsSection('${sec.key}')" class="mt-3 w-full py-2 rounded-xl border border-notion-border dark:border-notion-darkBorder hover:bg-notion-hover dark:hover:bg-notion-darkHover text-xs font-semibold text-notion-text dark:text-notion-darkText transition-colors">
                 더 보기 (+${remainingCount}개 남음)
               </button>`
            : '';

          return `
            <div class="p-6 rounded-3xl border border-notion-border dark:border-notion-darkBorder bg-white dark:bg-zinc-900 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-2">
                  <h3 class="text-base font-semibold">"${sec.title}" section</h3>
                  <span class="text-xs text-notion-muted">${rankedItems.length} word${rankedItems.length === 1 ? '' : 's'}</span>
                </div>
                <p class="text-xs text-notion-muted mb-2">Click any word to start practicing it immediately.</p>
                ${itemsHtml}
              </div>
              ${loadMoreHtml}
            </div>
          `;
        }).join('');
      },

      renderSettingsView() {
        const s = this.state.settings;
        document.querySelectorAll('.theme-opt-btn').forEach((btn) => {
          const isSelected = btn.getAttribute('data-theme-opt') === s.themeMode;
          btn.classList.toggle('bg-white', isSelected);
          btn.classList.toggle('dark:bg-zinc-900', isSelected);
          btn.classList.toggle('shadow-xs', isSelected);
          btn.classList.toggle('text-notion-text', isSelected);
          btn.classList.toggle('dark:text-notion-darkText', isSelected);
          btn.classList.toggle('text-notion-muted', !isSelected);
        });

        document.getElementById('setting-show-default-doodle').checked = s.showDefaultDoodle !== false;
        document.getElementById('setting-daily-new-limit').value = s.dailyNewLimit ?? 20;
        document.getElementById('setting-daily-review-limit').value = s.dailyReviewLimit ?? 100;
        document.getElementById('setting-keyboard-shortcuts').checked = s.keyboardShortcuts !== false;
        document.getElementById('setting-default-accent').value = s.defaultAccent || 'en-US';
        document.getElementById('setting-autoplay-tts').checked = Boolean(s.autoPlayPronunciation);
      },

      updateSetting(key, value) {
        this.state.settings[key] = value;
        if (key === 'themeMode') {
          this.applyTheme(value);
          this.renderSettingsView();
        }
        this.saveState();
        this.renderDashboard();
        this.showToast('Setting saved.');
      },

      confirmResetStudyProgress() {
        this.openConfirmModal(
          'Reset Study Progress',
          'This will keep all your decks, cards, explanations, and uploaded images intact, while resetting your review history, streak, and SRS intervals back to New. Proceed?',
          () => {
            const now = Date.now();
            this.state.cards = this.state.cards.map((c) => ({
              ...c,
              reviewCount: 0,
              easeFactor: 2.5,
              interval: 0,
              nextReviewDate: now,
              lastResult: null
            }));
            this.state.studyLogs = {};
            this.state.newStudiedLogs = {};
            this.saveState();
            this.renderAll();
            this.showToast('Study progress reset. All cards and images preserved.');
          }
        );
      },

      confirmDeleteAllData() {
        this.openConfirmModal(
          'Delete All Data',
          'Clears all active decks, cards, and history. An automatic emergency recovery snapshot will be saved in Trash & Recovery so you can undo this if needed.',
          async () => {
            await this.saveEmergencySafetySnapshot();
            await ImageDB.clearAll();
            await StateDB.clearState(this.STORAGE_KEY);
            localStorage.removeItem(this.STORAGE_KEY);
            await this.loadState();
            this.renderAll();
            this.navigate('trash');
            this.showToast('Workspace reset. Use "Restore Pre-Reset Workspace" to undo anytime.');
          }
        );
      },

      /* ---------------- EXPORT & IMPORT JSON (TRANSACTIONAL BACKUP/RESTORE) ---------------- */
      extractImageMetadata(dataUrl, cardId) {
        const match = /^data:([^;]+);base64,(.*)$/.exec(dataUrl || '');
        const mimeType = match ? match[1] : 'image/png';
        const base64Body = match ? match[2] : '';
        const byteSize = Math.round((base64Body.length * 3) / 4);
        return {
          cardId,
          mimeType,
          byteSize,
          storage: 'IndexedDB',
          updatedAt: Date.now()
        };
      },

      async exportJSON() {
        try {
          const allBlobs = await ImageDB.getAllImages();
          const imageMetadata = {};
          const imageBlobs = {};

          Object.entries(allBlobs).forEach(([cardId, dataUrl]) => {
            if (typeof dataUrl === 'string' && dataUrl.startsWith('data:')) {
              imageMetadata[cardId] = this.extractImageMetadata(dataUrl, cardId);
              imageBlobs[cardId] = dataUrl;
            }
          });

          const backupBundle = {
            schemaVersion: 2,
            app: 'LexiDeck',
            exportDate: new Date().toISOString(),
            decks: this.state.decks,
            cards: this.state.cards,
            reviewHistory: {
              studyLogs: this.state.studyLogs || {},
              newStudiedLogs: this.state.newStudiedLogs || {}
            },
            settings: this.state.settings || { ...this.DEFAULT_SETTINGS },
            imageMetadata,
            images: imageBlobs
          };

          const blob = new Blob([JSON.stringify(backupBundle)], { type: 'application/json' });
          const url = URL.createObjectURL(blob);
          const a = document.createElement('a');
          a.href = url;
          a.download = `lexideck-full-backup-${this.getTodayKey()}.json`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
          this.showToast(`Full backup exported (${Object.keys(imageBlobs).length} images included).`);
        } catch (err) {
          this.showToast('Failed to export backup file.');
        }
      },

      validateBackupBundle(parsed) {
        if (!parsed || typeof parsed !== 'object') {
          return { valid: false, error: 'Invalid JSON file format.' };
        }
        if (!Array.isArray(parsed.decks) || !Array.isArray(parsed.cards)) {
          return { valid: false, error: 'Missing required "decks" or "cards" arrays.' };
        }

        const deckIds = new Set();
        for (const d of parsed.decks) {
          if (!d || typeof d.id !== 'string' || !d.id.trim() || typeof d.name !== 'string') {
            return { valid: false, error: 'Invalid deck record detected (missing id or name).' };
          }
          if (deckIds.has(d.id)) {
            return { valid: false, error: `Duplicate deck ID inside backup file: ${d.id}` };
          }
          deckIds.add(d.id);
        }

        const cardIds = new Set();
        let orphanCards = 0;
        for (const c of parsed.cards) {
          if (!c || typeof c.id !== 'string' || !c.id.trim() || typeof c.word !== 'string') {
            return { valid: false, error: 'Invalid card record detected (missing id or word).' };
          }
          if (cardIds.has(c.id)) {
            return { valid: false, error: `Duplicate card ID inside backup file: ${c.id}` };
          }
          cardIds.add(c.id);
          if (!deckIds.has(c.deckId)) {
            orphanCards++;
          }
        }

        const imagesMap = (parsed.images && typeof parsed.images === 'object') ? parsed.images : {};
        for (const [imgCardId, dataUrl] of Object.entries(imagesMap)) {
          if (typeof dataUrl !== 'string' || !dataUrl.startsWith('data:image/')) {
            return { valid: false, error: `Corrupted Base64 image data for card: ${imgCardId}` };
          }
        }

        const existingDeckIds = new Set(this.state.decks.map((d) => d.id));
        const existingCardIds = new Set(this.state.cards.map((c) => c.id));
        const duplicateDecks = parsed.decks.filter((d) => existingDeckIds.has(d.id)).length;
        const duplicateCards = parsed.cards.filter((c) => existingCardIds.has(c.id)).length;

        return {
          valid: true,
          schemaVersion: parsed.schemaVersion || 1,
          exportDate: parsed.exportDate || 'Unknown',
          deckCount: parsed.decks.length,
          cardCount: parsed.cards.length,
          imageCount: Object.keys(imagesMap).length,
          orphanCards,
          duplicateDecks,
          duplicateCards
        };
      },

      importJSON(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(e.target.result);
            const report = this.validateBackupBundle(parsed);
            if (!report.valid) {
              this.showToast(`Validation failed: ${report.error}`);
              event.target.value = '';
              return;
            }
            this.pendingRestoreBundle = parsed;
            this.openRestoreModal(report);
          } catch (err) {
            this.showToast('Corrupted JSON file. Restore aborted safely.');
          }
          event.target.value = '';
        };
        reader.readAsText(file);
      },

      openRestoreModal(report) {
        const summaryBox = document.getElementById('restore-summary-box');
        summaryBox.innerHTML = `
          <div class="flex justify-between"><span class="text-notion-muted">Schema Version:</span><span class="font-mono font-semibold">v${report.schemaVersion}</span></div>
          <div class="flex justify-between"><span class="text-notion-muted">Export Date:</span><span class="font-medium">${this.escapeHtml(report.exportDate)}</span></div>
          <div class="flex justify-between"><span class="text-notion-muted">Contents:</span><span class="font-semibold">${report.deckCount} Decks &bull; ${report.cardCount} Cards &bull; ${report.imageCount} Original Images</span></div>
          <div class="flex justify-between"><span class="text-notion-muted">ID Collisions with Workspace:</span><span class="font-medium">${report.duplicateDecks} Decks, ${report.duplicateCards} Cards</span></div>
          ${report.orphanCards > 0 ? `<div class="text-amber-600 dark:text-amber-400 pt-1">Note: ${report.orphanCards} card(s) had missing deck links and will be auto-reassigned.</div>` : ''}
        `;
        document.getElementById('restore-modal').classList.remove('hidden');
      },

      closeRestoreModal() {
        this.pendingRestoreBundle = null;
        document.getElementById('restore-modal').classList.add('hidden');
      },

      async executeTransactionalRestore() {
        const bundle = this.pendingRestoreBundle;
        if (!bundle) return;

        const modeInput = document.querySelector('input[name="restore-mode"]:checked');
        const mode = modeInput ? modeInput.value : 'merge';

        const prevStateSnapshot = JSON.parse(JSON.stringify(this.state));
        const prevImagesSnapshot = await ImageDB.getAllImages();

        try {
          const incomingImages = (bundle.images && typeof bundle.images === 'object') ? bundle.images : {};
          const incomingHistory = bundle.reviewHistory || {
            studyLogs: bundle.studyLogs || {},
            newStudiedLogs: bundle.newStudiedLogs || {}
          };

          if (mode === 'replace') {
            const validDeckIds = new Set(bundle.decks.map((d) => d.id));
            const fallbackDeckId = bundle.decks[0]?.id || 'deck-restored-default';
            const nextDecks = bundle.decks.length > 0
              ? JSON.parse(JSON.stringify(bundle.decks))
              : [{ id: fallbackDeckId, name: 'Restored Deck', createdAt: Date.now() }];

            const nextCards = bundle.cards.map((c) => ({
              ...c,
              deckId: validDeckIds.has(c.deckId) ? c.deckId : nextDecks[0].id
            }));

            await ImageDB.clearAll();
            for (const [cardId, dataUrl] of Object.entries(incomingImages)) {
              await ImageDB.saveImage(cardId, dataUrl);
            }

            this.state = {
              theme: bundle.settings?.themeMode || this.state.theme,
              decks: nextDecks,
              cards: nextCards,
              trashDecks: Array.isArray(bundle.trashDecks) ? JSON.parse(JSON.stringify(bundle.trashDecks)) : [],
              trashCards: Array.isArray(bundle.trashCards) ? JSON.parse(JSON.stringify(bundle.trashCards)) : [],
              studyLogs: { ...(incomingHistory.studyLogs || {}) },
              newStudiedLogs: { ...(incomingHistory.newStudiedLogs || {}) },
              settings: { ...this.DEFAULT_SETTINGS, ...(bundle.settings || {}) }
            };
          } else {
            const existingDeckIds = new Set(this.state.decks.map((d) => d.id));
            const existingCardIds = new Set(this.state.cards.map((c) => c.id));
            const deckIdMap = new Map();
            const cardIdMap = new Map();

            const mergedDecks = [...this.state.decks];
            bundle.decks.forEach((d, idx) => {
              let targetDeckId = d.id;
              if (existingDeckIds.has(targetDeckId)) {
                targetDeckId = `${d.id}-imp-${Date.now()}-${idx}`;
              }
              existingDeckIds.add(targetDeckId);
              deckIdMap.set(d.id, targetDeckId);
              mergedDecks.push({ ...d, id: targetDeckId });
            });

            const fallbackDeckId = mergedDecks[0]?.id || 'deck-default';
            const mergedCards = [...this.state.cards];

            bundle.cards.forEach((c, idx) => {
              let targetCardId = c.id;
              if (existingCardIds.has(targetCardId)) {
                targetCardId = `${c.id}-imp-${Date.now()}-${idx}`;
              }
              existingCardIds.add(targetCardId);
              cardIdMap.set(c.id, targetCardId);

              const mappedDeckId = deckIdMap.get(c.deckId) || fallbackDeckId;
              mergedCards.push({ ...c, id: targetCardId, deckId: mappedDeckId });
            });

            for (const [origCardId, dataUrl] of Object.entries(incomingImages)) {
              const targetCardId = cardIdMap.get(origCardId) || origCardId;
              await ImageDB.saveImage(targetCardId, dataUrl);
            }

            const mergedStudyLogs = { ...(this.state.studyLogs || {}) };
            Object.entries(incomingHistory.studyLogs || {}).forEach(([day, count]) => {
              mergedStudyLogs[day] = (mergedStudyLogs[day] || 0) + (Number(count) || 0);
            });

            const mergedNewLogs = { ...(this.state.newStudiedLogs || {}) };
            Object.entries(incomingHistory.newStudiedLogs || {}).forEach(([day, count]) => {
              mergedNewLogs[day] = (mergedNewLogs[day] || 0) + (Number(count) || 0);
            });

            this.state.decks = mergedDecks;
            this.state.cards = mergedCards;
            this.state.trashDecks = Array.isArray(this.state.trashDecks) ? this.state.trashDecks : [];
            this.state.trashCards = Array.isArray(this.state.trashCards) ? this.state.trashCards : [];
            this.state.studyLogs = mergedStudyLogs;
            this.state.newStudiedLogs = mergedNewLogs;
          }
          await this.saveState(true);
          this.applyTheme(this.state.settings.themeMode || 'system');
          this.closeRestoreModal();
          this.renderAll();
          this.navigate('dashboard');
          this.showToast(`Backup successfully restored (${mode === 'replace' ? 'Replaced' : 'Merged'})!`);
        } catch (err) {
          this.state = prevStateSnapshot;
          await StateDB.saveState(this.STORAGE_KEY, prevStateSnapshot);
          try { localStorage.setItem(this.STORAGE_KEY, JSON.stringify(prevStateSnapshot)); } catch (_e) {}
          await ImageDB.clearAll();
          for (const [cardId, dataUrl] of Object.entries(prevImagesSnapshot)) {
            await ImageDB.saveImage(cardId, dataUrl);
          }
          this.closeRestoreModal();
          this.renderAll();
          this.showToast('Restore failed and was safely rolled back. No data was lost.');
        }
      },

      /* ---------------- KEYBOARD SHORTCUTS (WITH IME & INPUT PROTECTION) ---------------- */
      bindKeyboardShortcuts() {
        window.addEventListener('compositionstart', () => {
          this.isComposingIME = true;
        });
        window.addEventListener('compositionend', () => {
          this.isComposingIME = false;
        });

        window.addEventListener('keydown', (e) => {
          if (this.state.settings.keyboardShortcuts === false) return;
          if (this.isComposingIME || e.isComposing || e.keyCode === 229) return;

          const confirmModal = document.getElementById('confirm-modal');
          if (confirmModal && !confirmModal.classList.contains('hidden')) return;

          const restoreModal = document.getElementById('restore-modal');
          if (restoreModal && !restoreModal.classList.contains('hidden')) return;

          const deckForm = document.getElementById('deck-inline-form');
          if (deckForm && !deckForm.classList.contains('hidden')) return;

          const activeEl = document.activeElement;
          const activeTag = activeEl ? activeEl.tagName.toLowerCase() : '';
          const isEditingText = ['input', 'textarea', 'select'].includes(activeTag) || (activeEl && activeEl.isContentEditable);

          const studyView = document.getElementById('view-study');
          const fcView = document.getElementById('view-flashcard');
          const isStudyActive = studyView && !studyView.classList.contains('hidden');
          const isFcActive = fcView && !fcView.classList.contains('hidden');
          if (!isStudyActive && !isFcActive) return;

          if (!isEditingText && (e.key === 'ArrowLeft' || e.key === 'Home')) {
            e.preventDefault();
            if (isFcActive) this.prevReverseCard();
            else this.prevCard();
            return;
          }
          if (!isEditingText && (e.key === 'ArrowRight' || e.key === 'End')) {
            e.preventDefault();
            if (isFcActive) this.nextReverseCard();
            else this.nextCard();
            return;
          }

          if (!isEditingText && e.key === 'ArrowUp') {
            e.preventDefault();
            this.scrollActiveCardFace(-140);
            return;
          }
          if (!isEditingText && e.key === 'ArrowDown') {
            e.preventDefault();
            this.scrollActiveCardFace(140);
            return;
          }

          if (isEditingText) return;

          if (e.code === 'Space') {
            e.preventDefault();
            if (isFcActive) this.flipReverseCard();
            else this.flipCard();
          } else if (!e.ctrlKey && !e.metaKey && !e.altKey) {
            const keyStr = e.key || '';
            const keyLower = keyStr.toLowerCase();
            const isStudyReady = isStudyActive && this.isFlipped;
            const isFcReady = isFcActive && this.fcIsFlipped;

            if (isStudyReady || isFcReady) {
              if (keyStr === '1' || keyLower === 'z' || e.code === 'KeyZ') {
                e.preventDefault();
                if (isFcReady) this.rateReverseCard(1);
                else this.rateCard(1);
              } else if (keyStr === '2' || keyLower === 'x' || e.code === 'KeyX') {
                e.preventDefault();
                if (isFcReady) this.rateReverseCard(2);
                else this.rateCard(2);
              } else if (keyStr === '3' || keyLower === 'c' || e.code === 'KeyC') {
                e.preventDefault();
                if (isFcReady) this.rateReverseCard(3);
                else this.rateCard(3);
              } else if (keyStr === '4' || keyLower === 'v' || e.code === 'KeyV') {
                e.preventDefault();
                if (isFcReady) this.rateReverseCard(4);
                else this.rateCard(4);
              }
            }
          }
        });
      },

      openConfirmModal(title, message, onConfirm) {
        const modal = document.getElementById('confirm-modal');
        document.getElementById('confirm-title').textContent = title;
        document.getElementById('confirm-message').textContent = message;
        modal.classList.remove('hidden');

        const cancelBtn = document.getElementById('confirm-cancel-btn');
        const okBtn = document.getElementById('confirm-ok-btn');

        const cleanup = () => {
          modal.classList.add('hidden');
          cancelBtn.onclick = null;
          okBtn.onclick = null;
        };

        cancelBtn.onclick = cleanup;
        okBtn.onclick = async () => {
          cleanup();
          await onConfirm();
        };
      },

      showToast(message) {
        const container = document.getElementById('toast-container');
        const toast = document.createElement('div');
        toast.className = 'px-4 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-medium shadow-lg transition-opacity';
        toast.textContent = message;
        container.appendChild(toast);
        setTimeout(() => toast.remove(), 2800);
      },

      escapeHtml(str) {
        return (str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
      }
    };

    window.addEventListener('DOMContentLoaded', () => App.init());
  </script>
</body>
</html>
