import React, { useState, useEffect, useRef } from 'react';

// --- SISTEM AUDIO SINTETIK (AudioContext) ---
class SoundEffects {
  constructor() {
    this.ctx = null;
  }

  init() {
    if (!this.ctx) {
      this.ctx = new (window.AudioContext || window.webkitAudioContext)();
    }
  }

  playMeow() {
    this.init();
    const now = this.ctx.currentTime;
    const osc1 = this.ctx.createOscillator();
    const osc2 = this.ctx.createOscillator();
    const gainNode = this.ctx.createGain();

    osc1.type = 'triangle';
    osc2.type = 'sawtooth';

    osc1.frequency.setValueAtTime(400, now);
    osc1.frequency.exponentialRampToValueAtTime(850, now + 0.15);
    osc1.frequency.exponentialRampToValueAtTime(500, now + 0.65);

    osc2.frequency.setValueAtTime(405, now);
    osc2.frequency.exponentialRampToValueAtTime(855, now + 0.15);
    osc2.frequency.exponentialRampToValueAtTime(505, now + 0.65);

    gainNode.gain.setValueAtTime(0, now);
    gainNode.gain.linearRampToValueAtTime(0.2, now + 0.1);
    gainNode.gain.exponentialRampToValueAtTime(0.01, now + 0.65);

    const filter = this.ctx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(1500, now);

    osc1.connect(filter);
    osc2.connect(filter);
    filter.connect(gainNode);
    gainNode.connect(this.ctx.destination);

    osc1.start(now);
    osc2.start(now);
    osc1.stop(now + 0.7);
    osc2.stop(now + 0.7);
  }

  playCorrect() {
    this.init();
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sine';
    osc.frequency.setValueAtTime(523.25, now);
    osc.frequency.setValueAtTime(659.25, now + 0.12);
    osc.frequency.setValueAtTime(783.99, now + 0.24);

    gain.gain.setValueAtTime(0.15, now);
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.5);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start(now);
    osc.stop(now + 0.5);
  }

  playWrong() {
    this.init();
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(120, now);
    osc.frequency.linearRampToValueAtTime(80, now + 0.4);

    gain.gain.setValueAtTime(0.2, now);
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);

    const filter = this.ctx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(300, now);

    osc.connect(filter);
    filter.connect(gain);
    gain.connect(this.ctx.destination);

    osc.start(now);
    osc.stop(now + 0.4);
  }

  playClick() {
    this.init();
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sine';
    osc.frequency.setValueAtTime(600, now);
    osc.frequency.exponentialRampToValueAtTime(200, now + 0.08);

    gain.gain.setValueAtTime(0.1, now);
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start(now);
    osc.stop(now + 0.08);
  }

  playChirp() {
    this.init();
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'sine';
    osc.frequency.setValueAtTime(900, now);
    osc.frequency.exponentialRampToValueAtTime(1400, now + 0.05);

    gain.gain.setValueAtTime(0.05, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start(now);
    osc.stop(now + 0.05);
  }

  playHammer() {
    this.init();
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = 'triangle';
    osc.frequency.setValueAtTime(150, now);
    osc.frequency.exponentialRampToValueAtTime(40, now + 0.15);

    gain.gain.setValueAtTime(0.25, now);
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.15);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start(now);
    osc.stop(now + 0.15);
  }
}

const sfx = new SoundEffects();

export default function App() {
  // --- STATE PERMAINAN ---
  const [screen, setScreen] = useState(1);
  const [unlocked, setUnlocked] = useState({ perkataan: true, frasa: false, ayat: false, ayatCompleted: false });
  const [budiSpeaking, setBudiSpeaking] = useState(false);
  const [speechBubbleText, setSpeechBubbleText] = useState('');
  
  // Aktiviti 1: Perkataan
  const [clickedWords, setClickedWords] = useState({});
  const [draggedWord, setDraggedWord] = useState(null);
  const [boxMatches, setBoxMatches] = useState({
    surau: null, bumbung: null, lorong: null, warung: null, jambatan: null, pagar: null
  });
  const [wrongMatchAnim, setWrongMatchAnim] = useState(null);

  // Aktiviti 2: Frasa
  const [selectedPuzzlePiece, setSelectedPuzzlePiece] = useState(null);
  const [puzzleMatches, setPuzzleMatches] = useState({
    'rumah-teres': null,
    'jiran-baharu': null,
    'hormati-jiran': null,
    'sangat-rajin': null,
    'beramah-mesra': null
  });

  // Aktiviti 3: Ayat
  const [selectedSentence, setSelectedSentence] = useState(null);
  const [isRecording, setIsRecording] = useState(false);
  const [recordingTimer, setRecordingTimer] = useState(0);
  const [recordingDone, setRecordingDone] = useState(false);
  const [showRecordingModal, setShowRecordingModal] = useState(false);

  // Sekuen Animasi Penurunan Si Manja
  const [descentState, setDescentState] = useState('idle'); // 'idle', 'building_ladder', 'descending', 'reached_ground'

  // Konfeti hujung permainan
  const [confetti, setConfetti] = useState([]);

  const recordingIntervalRef = useRef(null);

  // --- BAHASA MELAYU SPEECH SYNTHESIS ---
  const speakMalay = (text, onEndCallback = null) => {
    if ('speechSynthesis' in window) {
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'ms-MY';
      utterance.rate = 0.85;
      utterance.pitch = 1.2;
      
      setBudiSpeaking(true);
      
      const speakingInterval = setInterval(() => {
        sfx.playChirp();
      }, 150);

      utterance.onend = () => {
        clearInterval(speakingInterval);
        setBudiSpeaking(false);
        if (onEndCallback) onEndCallback();
      };

      utterance.onerror = () => {
        clearInterval(speakingInterval);
        setBudiSpeaking(false);
        if (onEndCallback) onEndCallback();
      };

      window.speechSynthesis.speak(utterance);
    } else {
      setBudiSpeaking(true);
      setTimeout(() => {
        setBudiSpeaking(false);
        if (onEndCallback) onEndCallback();
      }, text.length * 70);
    }
  };

  // --- TRIGGER ANIMASI TANGGA TERAKHIR DAN SI MANJA TURUN ---
  useEffect(() => {
    if (screen === 6 && unlocked.ayatCompleted) {
      setDescentState('building_ladder');
      let text = "Wah! Kerja yang menakjubkan! Tangga terakhir sedang dibina. Mari kita saksikan Si Manja turun menemui tuannya dengan selamat!";
      setSpeechBubbleText(text);
      speakMalay(text);

      // Ketukan tukul membina tangga
      let h1 = setTimeout(() => sfx.playHammer(), 500);
      let h2 = setTimeout(() => sfx.playHammer(), 1000);
      let h3 = setTimeout(() => sfx.playHammer(), 1500);

      // Mula turun tangga selepas tangga siap
      const t1 = setTimeout(() => {
        setDescentState('descending');
        sfx.playMeow();
      }, 2500);

      // Sampai ke tanah / dakapan tuan
      const t2 = setTimeout(() => {
        setDescentState('reached_ground');
        sfx.playCorrect();
        sfx.playMeow();
      }, 6000);

      // Melangkah ke skrin kejayaan 8
      const t3 = setTimeout(() => {
        setScreen(8);
      }, 8500);

      return () => {
        clearTimeout(h1);
        clearTimeout(h2);
        clearTimeout(h3);
        clearTimeout(t1);
        clearTimeout(t2);
        clearTimeout(t3);
      };
    }
  }, [screen, unlocked.ayatCompleted]);

  // --- TRIGGER SOUNDS & VOICES PER SKRIN ---
  useEffect(() => {
    let text = "";
    if (screen === 1) {
      text = "Bantulah Si Manja turun dari pokok. Klik atau sentuh pada papan tanda PERKATAAN untuk memulakan aktiviti.";
      setSpeechBubbleText(text);
      setTimeout(() => {
        speakMalay(text);
        sfx.playMeow();
      }, 500);
    } else if (screen === 2) {
      text = "Sebut dan baca setiap perkataan. Sila klik atau sentuh butang perkataan di bawah untuk mendengar sebutan yang betul.";
      setSpeechBubbleText(text);
      speakMalay(text);
    } else if (screen === 3) {
      text = "Sila dengar sebutan kad perkataan, kemudian padankan ke kotak gambar yang betul di bawah.";
      setSpeechBubbleText(text);
      speakMalay(text);
    } else if (screen === 4) {
      text = "Bagus! Tangga bahagian bawah sudah mula dibina! Klik atau sentuh pada papan tanda FRASA untuk membuat aktiviti seterusnya.";
      setSpeechBubbleText(text);
      setTimeout(() => {
        speakMalay(text);
        sfx.playMeow();
      }, 500);
    } else if (screen === 5) {
      text = "Mari padankan frasa di bawah ke dalam kawasan peta kejiranan yang sesuai mengikut pembayang gambar bantuan.";
      setSpeechBubbleText(text);
      speakMalay(text);
    } else if (screen === 6 && !unlocked.ayatCompleted) {
      text = "Luar biasa! Tangga menyelamat bahagian tengah sudah pun siap dibina! Sila sentuh papan tanda AYAT untuk memulakan misi menyelamat.";
      setSpeechBubbleText(text);
      setTimeout(() => {
        speakMalay(text);
        sfx.playMeow();
      }, 500);
    } else if (screen === 7) {
      text = "Baca ayat secara kuat dengan sebutan yang betul. Klik atau sentuh butang RAKAM untuk merakam bacaan lisan anda.";
      setSpeechBubbleText(text);
      speakMalay(text);
    } else if (screen === 8) {
      text = "Syabas dan tahniah! Anda berjaya membantu menyelamatkan Si Manja yang comel!";
      setSpeechBubbleText(text);
      speakMalay(text);
      sfx.playMeow();
      triggerConfetti();
    }
  }, [screen]);

  // --- TRIGGER CONFETTI CELEBRATION ---
  const triggerConfetti = () => {
    const arr = [];
    const colors = ['#f43f5e', '#3b82f6', '#10b981', '#f59e0b', '#ec4899', '#8b5cf6'];
    for (let i = 0; i < 80; i++) {
      arr.push({
        id: i,
        x: Math.random() * 100,
        y: -10 - Math.random() * 20,
        color: colors[Math.floor(Math.random() * colors.length)],
        size: Math.random() * 12 + 6,
        delay: Math.random() * 3,
        rotation: Math.random() * 360
      });
    }
    setConfetti(arr);
  };

  // --- KAWALAN DIALOG BUDI ---
  const triggerBudiVoiceCurrentScreen = () => {
    speakMalay(speechBubbleText);
  };

  // --- AKTIVITI 1: PERKATAAN ---
  const wordsSkrin2 = [
    { id: 'taman', text: 'taman', bg: 'bg-emerald-500 hover:bg-emerald-600', icon: '🌳', isTaman: true },
    { id: 'harmoni', text: 'harmoni', bg: 'bg-indigo-500 hover:bg-indigo-600', icon: '🎶' },
    { id: 'bermain', text: 'bermain', bg: 'bg-sky-500 hover:bg-sky-600', icon: '⚽' },
    { id: 'memanjat', text: 'memanjat', bg: 'bg-amber-500 hover:bg-amber-600', icon: '🧗' },
    { id: 'papan-gelongsor', text: 'papan gelongsor', bg: 'bg-rose-500 hover:bg-rose-600', icon: '🛝' }
  ];

  const handleWordClickSkrin2 = (item) => {
    sfx.playClick();
    speakMalay(item.text);
    setClickedWords(prev => ({ ...prev, [item.id]: true }));
  };

  // Cek jika kesemua 5 butang telah ditekan
  const allWordsClicked = wordsSkrin2.every(w => clickedWords[w.id]);

  // Padanan Kotak Skrin 3
  const wordsToMatch = [
    { text: 'jambatan' },
    { text: 'pagar' },
    { text: 'warung' },
    { text: 'surau' },
    { text: 'lorong' },
    { text: 'bumbung' }
  ];

  const boxesSkrin3 = [
    { id: 'surau', icon: '🕌' },
    { id: 'bumbung', icon: '🏠' },
    { id: 'lorong', icon: '🛣️' },
    { id: 'warung', icon: '🏪' },
    { id: 'jambatan', icon: '🌉' },
    { id: 'pagar', icon: '🚧' }
  ];

  // Drag and Drop / Click to Match
  const handleDragStart = (e, text) => {
    setDraggedWord(text);
  };

  const handleDrop = (boxId) => {
    if (!draggedWord) return;
    checkMatch(draggedWord, boxId);
    setDraggedWord(null);
  };

  const handleBoxClickMatch = (boxId) => {
    if (draggedWord) {
      checkMatch(draggedWord, boxId);
    }
  };

  const checkMatch = (word, boxId) => {
    if (word === boxId) {
      sfx.playCorrect();
      setBoxMatches(prev => ({ ...prev, [boxId]: word }));
      setDraggedWord(null);
      
      const updatedMatches = { ...boxMatches, [boxId]: word };
      const completedAll = Object.values(updatedMatches).every(val => val !== null);
      if (completedAll) {
        setTimeout(() => {
          speakMalay("Tahniah, anda berjaya memadankan semua perkataan!", () => {
            setUnlocked(prev => ({ ...prev, frasa: true }));
            setScreen(4); // Balik ke Home untuk Tangga 1
          });
        }, 1200);
      }
    } else {
      sfx.playWrong();
      setWrongMatchAnim(word);
      setDraggedWord(null); // Clear highlight on error immediately
      setTimeout(() => setWrongMatchAnim(null), 600);
    }
  };

  // --- AKTIVITI 2: FRASA ---
  const puzzlePieces = [
    { id: 'rumah-teres', phrase: 'rumah teres' },
    { id: 'jiran-baharu', phrase: 'jiran baharu' },
    { id: 'hormati-jiran', phrase: 'hormati jiran' },
    { id: 'sangat-rajin', phrase: 'sangat rajin' },
    { id: 'beramah-mesra', phrase: 'beramah mesra' }
  ];

  // Bantuan visual berkualiti tinggi bermodelkan 3D Isometrik & Pencahayaan Cerunan Terperinci (Detailed 3D SVGs)
  const puzzleSlots = [
    { 
      id: 'rumah-teres', 
      label: 'Kawasan 1',
      hintIcon: (
        <svg viewBox="0 0 140 90" className="w-full h-24">
          <defs>
            <linearGradient id="roofGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#f87171" />
              <stop offset="100%" stopColor="#991b1b" />
            </linearGradient>
            <linearGradient id="wallPink" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stopColor="#fecdd3" />
              <stop offset="100%" stopColor="#e11d48" />
            </linearGradient>
            <linearGradient id="wallBlue" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stopColor="#dbeafe" />
              <stop offset="100%" stopColor="#2563eb" />
            </linearGradient>
            <linearGradient id="wallGreen" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stopColor="#dcfce7" />
              <stop offset="100%" stopColor="#16a34a" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="140" height="90" fill="#f0fdfa" rx="8" />
          <ellipse cx="70" cy="76" rx="60" ry="10" fill="#cbd5e1" opacity="0.6"/>
          
          {/* Rumah 1 3D */}
          <polygon points="12,42 42,42 42,70 12,70" fill="url(#wallPink)" stroke="#be123c" strokeWidth="0.5" />
          <polygon points="42,42 50,36 50,64 42,70" fill="#9f1239" />
          <polygon points="7,42 27,18 47,42" fill="url(#roofGrad)" stroke="#7f1d1d" strokeWidth="0.5" />
          <polygon points="27,18 40,14 50,36 47,42" fill="#7f1d1d" />
          <rect x="23" y="52" width="10" height="18" rx="1" fill="#4c1d95" />
          <circle cx="26" cy="61" r="1" fill="#facc15" />

          {/* Rumah 2 3D (Bersambung / Teres) */}
          <polygon points="50,42 80,42 80,70 50,70" fill="url(#wallBlue)" stroke="#1d4ed8" strokeWidth="0.5" />
          <polygon points="80,42 88,36 88,64 80,70" fill="#1e40af" />
          <polygon points="45,42 65,18 85,42" fill="#3b82f6" stroke="#1d4ed8" strokeWidth="0.5" />
          <polygon points="65,18 78,14 88,36 85,42" fill="#1d4ed8" />
          <rect x="61" y="52" width="10" height="18" rx="1" fill="#1e1b4b" />
          <circle cx="64" cy="61" r="1" fill="#facc15" />

          {/* Rumah 3 3D (Bersambung / Teres) */}
          <polygon points="88,42 118,42 118,70 88,70" fill="url(#wallGreen)" stroke="#15803d" strokeWidth="0.5" />
          <polygon points="118,42 126,36 126,64 118,70" fill="#14532d" />
          <polygon points="83,42 103,18 123,42" fill="#22c55e" stroke="#15803d" strokeWidth="0.5" />
          <polygon points="103,18 116,14 126,36 123,42" fill="#15803d" />
          <rect x="99" y="52" width="10" height="18" rx="1" fill="#022c22" />
          <circle cx="102" cy="61" r="1" fill="#facc15" />
        </svg>
      )
    },
    { 
      id: 'jiran-baharu', 
      label: 'Kawasan 2',
      hintIcon: (
        <svg viewBox="0 0 140 90" className="w-full h-24">
          <defs>
            <linearGradient id="truckBody" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#f59e0b" />
              <stop offset="100%" stopColor="#b45309" />
            </linearGradient>
            <linearGradient id="truckCab" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stopColor="#94a3b8" />
              <stop offset="100%" stopColor="#475569" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="140" height="90" fill="#fdf4ff" rx="8" />
          <ellipse cx="70" cy="74" rx="60" ry="12" fill="#cbd5e1" opacity="0.6"/>
          
          {/* Rumah Isometrik 3D Latar Belakang */}
          <g opacity="0.45" transform="translate(10, 5)">
            <polygon points="10,25 35,25 35,55 10,55" fill="#fef3c7" stroke="#b45309" strokeWidth="1"/>
            <polygon points="35,25 45,20 45,50 35,55" fill="#f59e0b" />
            <polygon points="5,25 22.5,8 40,25" fill="#ef4444"/>
            <polygon points="22.5,8 35,3 45,20 40,25" fill="#b91c1c" />
          </g>

          {/* Lori Mengangkat Barang 3D (3D Moving Truck) */}
          {/* Cargo box (3D block) */}
          <polygon points="40,30 90,25 90,56 40,61" fill="url(#truckBody)" stroke="#78350f" strokeWidth="0.5"/>
          <polygon points="90,25 106,20 106,51 90,56" fill="#78350f" />
          {/* Cabin (3D Front) */}
          <polygon points="106,36 120,33 120,49 106,51" fill="url(#truckCab)" stroke="#334155" strokeWidth="0.5"/>
          <polygon points="120,33 128,39 128,49 120,49" fill="#1e293b"/>
          {/* Windows 3D */}
          <polygon points="108,39 118,37 118,44 108,46" fill="#e0f2fe"/>
          {/* Roda / Wheels 3D */}
          <ellipse cx="54" cy="64" rx="8" ry="6" fill="#0f172a"/>
          <ellipse cx="54" cy="64" rx="3.5" ry="2.5" fill="#e2e8f0"/>
          <ellipse cx="80" cy="59" rx="8" ry="6" fill="#0f172a"/>
          <ellipse cx="80" cy="59" rx="3.5" ry="2.5" fill="#e2e8f0"/>
          <ellipse cx="114" cy="54" rx="7" ry="5" fill="#0f172a"/>

          {/* Kotak-kotak Kargo 3D di Atas Tanah */}
          <g transform="translate(10, 52)">
            <polygon points="5,10 13,6 21,10 13,14" fill="#fbbf24" stroke="#78350f" strokeWidth="0.5"/>
            <polygon points="5,10 13,14 13,24 5,20" fill="#d97706" />
            <polygon points="13,14 21,10 21,20 13,24" fill="#92400e" />
          </g>
          <g transform="translate(23, 56)">
            <polygon points="5,8 11,5 17,8 11,11" fill="#f59e0b" stroke="#78350f" strokeWidth="0.5"/>
            <polygon points="5,8 11,11 11,19 5,16" fill="#d97706" />
            <polygon points="11,11 17,8 17,16 11,19" fill="#92400e" />
          </g>
        </svg>
      )
    },
    { 
      id: 'hormati-jiran', 
      label: 'Kawasan 3',
      hintIcon: (
        <svg viewBox="0 0 140 90" className="w-full h-24">
          <defs>
            <linearGradient id="bgGrad" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stopColor="#f0fdf4" />
              <stop offset="100%" stopColor="#bbf7d0" />
            </linearGradient>
            <radialGradient id="sunGlow" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stopColor="#fef08a" stopOpacity="1" />
              <stop offset="100%" stopColor="#facc15" stopOpacity="0" />
            </radialGradient>
            <linearGradient id="elderRobe" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#d8b4fe" />
              <stop offset="100%" stopColor="#7e22ce" />
            </linearGradient>
            <linearGradient id="kidShirt" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#60a5fa" />
              <stop offset="100%" stopColor="#1d4ed8" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="140" height="90" fill="url(#bgGrad)" rx="8" />
          <circle cx="70" cy="40" r="35" fill="url(#sunGlow)" />
          
          <g transform="translate(10, 5)">
            {/* Warga Emas 3D (Kiri) */}
            <ellipse cx="35" cy="62" rx="15" ry="5" fill="#15803d" opacity="0.3" />
            {/* Jubah Volumetrik */}
            <path d="M 22,60 C 22,42 48,42 48,60 Z" fill="url(#elderRobe)" stroke="#581c87" strokeWidth="1" />
            {/* Kepala & Rambut 3D */}
            <circle cx="35" cy="30" r="10" fill="#fbcfe8" stroke="#db2777" strokeWidth="0.5"/>
            <path d="M 25,28 Q 35,21 45,28" stroke="#e2e8f0" strokeWidth="5.5" fill="none" strokeLinecap="round" />
            {/* Salaman Tangan Kiri */}
            <path d="M 38,46 Q 50,44 58,48" stroke="#fbcfe8" strokeWidth="4" strokeLinecap="round" fill="none" />
            {/* Tongkat Kayu 3D */}
            <line x1="20" y1="42" x2="15" y2="65" stroke="#78350f" strokeWidth="3.5" strokeLinecap="round" />

            {/* Murid Menunduk Hormat 3D (Kanan) */}
            <ellipse cx="82" cy="64" rx="12" ry="4" fill="#15803d" opacity="0.3" />
            {/* Badan Menunduk */}
            <path d="M 70,62 C 70,48 90,44 94,62 Z" fill="url(#kidShirt)" stroke="#172554" strokeWidth="1" />
            {/* Kepala */}
            <circle cx="78" cy="34" r="9" fill="#fbcfe8" stroke="#db2777" strokeWidth="0.5"/>
            <path d="M 69,31 C 72,25 82,25 84,32" fill="#1e293b" />
            {/* Sentuhan Tangan Hormat (3D Depth Handshake) */}
            <path d="M 74,45 Q 64,44 58,48" stroke="#fbcfe8" strokeWidth="4.5" strokeLinecap="round" fill="none" />
          </g>
          {/* Simbol Kasih Sayang Terapung 3D */}
          <path d="M 70,22 Q 70,16 65,18 Q 61,16 61,22 Q 61,28 65,31 Q 70,28 70,22 Z" fill="#ef4444" className="animate-bounce" style={{ animationDuration: '3s' }} />
        </svg>
      )
    },
    { 
      id: 'sangat-rajin', 
      label: 'Kawasan 4',
      hintIcon: (
        <svg viewBox="0 0 140 90" className="w-full h-24">
          <defs>
            <linearGradient id="binGrad" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stopColor="#4ade80" />
              <stop offset="35%" stopColor="#22c55e" />
              <stop offset="100%" stopColor="#15803d" />
            </linearGradient>
            <linearGradient id="binInner" x1="0%" y1="0%" x2="100%" y2="0%">
              <stop offset="0%" stopColor="#14532d" />
              <stop offset="100%" stopColor="#166534" />
            </linearGradient>
            <linearGradient id="broomStraw" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#fef08a" />
              <stop offset="100%" stopColor="#ca8a04" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="140" height="90" fill="#ecfeff" rx="8" />
          
          {/* Bebebayang Tong & Penyapu */}
          <ellipse cx="40" cy="68" rx="18" ry="7" fill="#cbd5e1" opacity="0.8"/>
          <ellipse cx="90" cy="71" rx="22" ry="6" fill="#cbd5e1" opacity="0.5"/>

          {/* Tong Kitar Semula 3D Selinder (3D Cylinder Recycle Bin) */}
          {/* Badan Tong */}
          <path d="M 22,35 A 18,6 0 0,0 58,35 L 58,65 A 18,6 0 0,1 22,65 Z" fill="url(#binGrad)" stroke="#166534" strokeWidth="0.5" />
          {/* Corong Atas */}
          <ellipse cx="40" cy="35" rx="18" ry="6" fill="url(#binInner)" stroke="#166534" strokeWidth="1" />
          {/* Penutup Terapung 3D */}
          <ellipse cx="40" cy="26" rx="18" ry="5" fill="#22c55e" stroke="#15803d" strokeWidth="1" />
          <path d="M 22,26 L 22,31 A 18,5 0 0,0 58,31 L 58,26 Z" fill="#15803d" />
          {/* Logo Anak Panah Kitar Semula 3D */}
          <path d="M 34,46 L 40,40 L 46,46" fill="none" stroke="#fef08a" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"/>
          <path d="M 40,40 L 40,56" fill="none" stroke="#fef08a" strokeWidth="2.5" strokeLinecap="round"/>

          {/* Penyapu 3D Isometrik & Daun-daun Berguguran */}
          <g transform="translate(70, 10)">
            {/* Batang Selinder */}
            <line x1="15" y1="10" x2="35" y2="48" stroke="#78350f" strokeWidth="4.5" strokeLinecap="round" />
            <line x1="16.5" y1="10" x2="36.5" y2="48" stroke="#f59e0b" strokeWidth="1.5" strokeLinecap="round" /> {/* Highlight */}
            {/* Kepala Lidi Volumetrik */}
            <path d="M 31,42 L 13,58 C 10,63 24,67 38,64 L 38,48 Z" fill="url(#broomStraw)" stroke="#a16207" strokeWidth="1" />
            {/* Garis Aksi Pembersihan 3D */}
            <path d="M 12,65 Q 25,69 42,65" stroke="#a5f3fc" strokeWidth="3" fill="none" strokeLinecap="round" opacity="0.8" />
            {/* Daun-daun Autumn Shaded */}
            <path d="M 8,55 C 4,55 6,50 10,52 Z" fill="#ea580c" stroke="#9a3412" strokeWidth="0.5"/>
            <path d="M 42,58 C 38,58 40,53 44,55 Z" fill="#ca8a04" stroke="#854d0e" strokeWidth="0.5"/>
          </g>
        </svg>
      )
    },
    { 
      id: 'beramah-mesra', 
      label: 'Kawasan 5',
      hintIcon: (
        <svg viewBox="0 0 140 90" className="w-full h-24">
          <defs>
            <linearGradient id="fenceGrad" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" stopColor="#f59e0b" />
              <stop offset="100%" stopColor="#78350f" />
            </linearGradient>
            <linearGradient id="bubbleBlue" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#38bdf8" />
              <stop offset="100%" stopColor="#0369a1" />
            </linearGradient>
            <linearGradient id="bubblePink" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#f472b6" />
              <stop offset="100%" stopColor="#be185d" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="140" height="90" fill="#fff1f2" rx="8" />
          
          {/* Rumput Lereng Isometrik 3D */}
          <polygon points="0,55 140,48 140,90 0,90" fill="#10b981" />
          <polygon points="0,55 140,48 140,57 0,64" fill="#059669" />

          {/* Pagar Kayu Berdimensi 3D (3D Perspective Wooden Fence) */}
          <g transform="translate(10, 20)">
            {/* Rel melintang dengan ketebalan */}
            <rect x="5" y="30" width="110" height="4.5" fill="#92400e" />
            <rect x="5" y="31.5" width="110" height="1.5" fill="#fbbf24" />
            <rect x="5" y="42" width="110" height="4.5" fill="#78350f" />

            {/* Papan menegak dengan sisi tebal 3D */}
            {/* Slat 1 */}
            <rect x="15" y="16" width="9" height="34" fill="url(#fenceGrad)" rx="1" />
            <rect x="24" y="16" width="2" height="34" fill="#78350f" />
            
            {/* Slat 2 */}
            <rect x="42" y="16" width="9" height="34" fill="url(#fenceGrad)" rx="1" />
            <rect x="51" y="16" width="2" height="34" fill="#78350f" />
            
            {/* Slat 3 */}
            <rect x="69" y="16" width="9" height="34" fill="url(#fenceGrad)" rx="1" />
            <rect x="78" y="16" width="2" height="34" fill="#78350f" />

            {/* Slat 4 */}
            <rect x="96" y="16" width="9" height="34" fill="url(#fenceGrad)" rx="1" />
            <rect x="105" y="16" width="2" height="34" fill="#78350f" />
          </g>

          {/* Dialog Sembang Terapung 3D (3D Glossy Chat Bubbles) */}
          {/* Kiri */}
          <g transform="translate(20, 6)" className="animate-bounce" style={{ animationDuration: '4s' }}>
            <ellipse cx="22" cy="18" rx="18" ry="12" fill="url(#bubbleBlue)" filter="drop-shadow(0px 3px 2px rgba(0,0,0,0.3))" />
            <polygon points="22,28 14,35 28,29" fill="#0369a1" />
            {/* Jantung Putih */}
            <path d="M 22,19 Q 22,16 20,17 Q 18,16 18,19 Q 18,22 20,24 Q 22,22 22,19 Z" fill="#fff" />
          </g>

          {/* Kanan */}
          <g transform="translate(75, 2)" className="animate-bounce" style={{ animationDuration: '3.5s' }}>
            <ellipse cx="22" cy="18" rx="18" ry="12" fill="url(#bubblePink)" filter="drop-shadow(0px 3px 2px rgba(0,0,0,0.3))" />
            <polygon points="22,28 30,35 16,29" fill="#be185d" />
            {/* Senyuman Putih */}
            <circle cx="17" cy="16" r="1.5" fill="#fff" />
            <circle cx="27" cy="16" r="1.5" fill="#fff" />
            <path d="M 18,21 Q 22,25 26,21" stroke="#fff" strokeWidth="2" fill="none" />
          </g>
        </svg>
      )
    }
  ];

  const selectPuzzlePiece = (id) => {
    sfx.playClick();
    speakMalay(puzzlePieces.find(p => p.id === id).phrase);
    setSelectedPuzzlePiece(id);
  };

  const placePuzzlePiece = (slotId) => {
    if (!selectedPuzzlePiece) return;
    
    if (selectedPuzzlePiece === slotId) {
      sfx.playCorrect();
      setPuzzleMatches(prev => ({ ...prev, [slotId]: selectedPuzzlePiece }));
      setSelectedPuzzlePiece(null);

      const updatedMatches = { ...puzzleMatches, [slotId]: selectedPuzzlePiece };
      const allDone = Object.values(updatedMatches).every(val => val !== null);
      if (allDone) {
        setTimeout(() => {
          speakMalay("Tahniah! Semua frasa telah disusun dengan betul!", () => {
            setUnlocked(prev => ({ ...prev, ayat: true }));
            setScreen(6); // Balik ke Home untuk Tangga 2
          });
        }, 1200);
      }
    } else {
      sfx.playWrong();
      setWrongMatchAnim(selectedPuzzlePiece);
      setSelectedPuzzlePiece(null); // Reset highlight immediately
      setTimeout(() => setWrongMatchAnim(null), 600);
    }
  };

  // --- AKTIVITI 3: AYAT ---
  const sentencesSkrin7 = [
    "Dafi tinggal di Taman Nuri.",
    "Chi Han ialah jiran Dafi.",
    "Hubungan mereka sangat rapat.",
    "Dafi selalu berjumpa dengan Chi Han.",
    "Mereka selalu bermain bersama-sama."
  ];

  const toggleRecording = () => {
    sfx.playClick();
    if (isRecording) {
      setIsRecording(false);
      clearInterval(recordingIntervalRef.current);
      setRecordingDone(true);
    } else {
      setIsRecording(true);
      setRecordingTimer(0);
      setRecordingDone(false);
      recordingIntervalRef.current = setInterval(() => {
        setRecordingTimer(prev => prev + 1);
      }, 1000);
    }
  };

  const handleHantarSkrin7 = () => {
    sfx.playCorrect();
    setShowRecordingModal(true);
    setTimeout(() => {
      setShowRecordingModal(false);
      setUnlocked(prev => ({ ...prev, ayatCompleted: true }));
      setScreen(6);
    }, 2500);
  };

  // Logik posisi animasi penurunan Si Manja
  let catPositionStyle = { top: '65px', left: '105px' };
  if (screen === 6 && unlocked.ayatCompleted) {
    if (descentState === 'building_ladder') {
      catPositionStyle = { top: '65px', left: '105px', transform: 'scale(1)' };
    } else if (descentState === 'descending') {
      catPositionStyle = { top: '210px', left: '170px', transform: 'scale(0.9) rotate(20deg)' };
    } else if (descentState === 'reached_ground') {
      catPositionStyle = { top: '340px', left: '200px', transform: 'scale(1) rotate(0deg)' };
    }
  }

  return (
    <div className="min-h-screen bg-slate-900 text-white font-sans flex flex-col items-center justify-between overflow-x-hidden relative selection:bg-rose-500 selection:text-white pb-6">
      
      {/* BACKGROUND GLOW */}
      <div className="absolute top-1/4 left-1/4 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
      <div className="absolute bottom-1/4 right-1/4 w-96 h-96 bg-indigo-500/10 rounded-full blur-3xl pointer-events-none"></div>

      {/* CONFETTI CELEBRATION */}
      {screen === 8 && confetti.map((c) => (
        <div
          key={c.id}
          className="absolute rounded-sm animate-fall z-50 pointer-events-none"
          style={{
            left: `${c.x}%`,
            top: `${c.y}%`,
            width: `${c.size}px`,
            height: `${c.size}px`,
            backgroundColor: c.color,
            animationDelay: `${c.delay}s`,
            transform: `rotate(${c.rotation}deg)`,
            opacity: 0.8
          }}
        />
      ))}

      {/* HEADER */}
      <header className="w-full max-w-6xl px-4 py-4 mt-2 flex flex-col md:flex-row items-center justify-between gap-3 border-b border-slate-800 z-10 bg-slate-950/40 backdrop-blur-md rounded-2xl">
        <div className="flex items-center gap-3">
          <div className="bg-gradient-to-tr from-rose-500 to-orange-400 p-2.5 rounded-xl shadow-lg shadow-rose-500/20">
            <span className="text-2xl">🐱</span>
          </div>
          <div>
            <h1 className="text-xl md:text-2xl font-black bg-gradient-to-r from-rose-400 via-amber-300 to-emerald-400 bg-clip-text text-transparent uppercase tracking-wider">
              Selamatkan Si Manja
            </h1>
            <p className="text-xs text-slate-400 font-medium">Standard Pembelajaran: SP 3.1.2 (Membaca Mekanis)</p>
          </div>
        </div>

        <div className="flex items-center gap-2">
          <span className="text-xs uppercase tracking-widest text-slate-400 font-bold bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-700">
            Skrin {screen}/8
          </span>
          <div className="flex gap-1">
            {[1, 2, 3, 4, 5, 6, 7, 8].map((s) => (
              <div
                key={s}
                className={`h-2.5 rounded-full transition-all duration-300 ${
                  screen === s ? 'w-6 bg-gradient-to-r from-rose-500 to-orange-400' : 'w-2.5 bg-slate-700'
                }`}
              />
            ))}
          </div>
        </div>
      </header>

      {/* MAIN CONTAINER */}
      <main className="w-full max-w-6xl px-4 py-6 flex-1 flex flex-col lg:flex-row gap-6 items-stretch justify-center z-10">
        
        {/* PANEL KIRI - INTERAKTIF & PERMAINAN */}
        <div className="flex-1 bg-slate-950/70 border-2 border-slate-800/80 rounded-3xl p-4 md:p-6 shadow-2xl relative flex flex-col justify-between min-h-[460px] md:min-h-[520px]">
          
          {/* SKRIN 1, 4, 6: MENU UTAMA POKOK DENGAN TANGGA DAN ANIMASI DESCENT */}
          {(screen === 1 || screen === 4 || screen === 6) && (
            <div className="flex-1 flex flex-col md:flex-row gap-6 items-center justify-between h-full relative">
              
              {/* Ilustrasi Pokok Dan Si Manja (Serta Tuannya yang Menanti) */}
              <div className="w-full md:w-3/5 h-64 md:h-96 relative bg-gradient-to-b from-sky-400/10 to-emerald-500/5 border border-emerald-500/10 rounded-2xl overflow-hidden flex items-center justify-center shadow-inner">
                <div className="absolute top-4 left-6 opacity-30 animate-pulse text-2xl">☁️</div>
                <div className="absolute top-10 right-10 opacity-20 animate-bounce text-4xl" style={{ animationDuration: '6s' }}>☁️</div>

                <svg viewBox="0 0 400 400" className="w-full h-full absolute inset-0 select-none">
                  {/* Daun Pokok Background */}
                  <path d="M 200,80 C 120,40 100,120 120,160 C 90,180 120,240 160,220 C 180,260 250,260 270,220 C 310,240 320,180 300,150 C 320,100 260,50 200,80 Z" fill="#1b4332" opacity="0.6"/>
                  <path d="M 210,90 C 140,50 120,130 140,170 C 110,190 140,245 180,230 C 200,270 260,260 280,230 C 315,245 325,190 305,160 C 310,110 270,60 210,90 Z" fill="#2d6a4f" />
                  
                  {/* Batang Pokok */}
                  <path d="M 180,400 Q 185,300 170,240 T 150,150 L 230,150 Q 220,220 200,300 T 210,400 Z" fill="#582f0e" />
                  <path d="M 155,160 Q 120,130 80,120 L 90,100 Q 130,115 170,140 Z" fill="#582f0e" />
                  <path d="M 215,180 Q 260,160 310,145 L 320,160 Q 275,175 225,195 Z" fill="#4c270a" />
                  
                  {/* Daun Foreground */}
                  <circle cx="120" cy="120" r="45" fill="#40916c" />
                  <circle cx="280" cy="140" r="50" fill="#40916c" />
                  <circle cx="190" cy="80" r="55" fill="#52b788" />
                  <circle cx="160" cy="130" r="40" fill="#74c69d" opacity="0.9" />
                  <circle cx="230" cy="120" r="45" fill="#74c69d" opacity="0.9" />

                  {/* TANGGA DINAMIK */}
                  {/* Bahagian Bawah (Dibina selepas Perkataan selesai - Screen 4, 6) */}
                  {(unlocked.frasa || unlocked.ayat || unlocked.ayatCompleted) && (
                    <g opacity="0.95" className="animate-scaleIn">
                      <line x1="180" y1="400" x2="160" y2="280" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="210" y1="400" x2="190" y2="280" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="178" y1="385" x2="208" y2="385" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="173" y1="355" x2="203" y2="355" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="168" y1="325" x2="198" y2="325" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="163" y1="295" x2="193" y2="295" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                    </g>
                  )}

                  {/* Bahagian Tengah (Dibina selepas Frasa selesai - Screen 6) */}
                  {(unlocked.ayat || unlocked.ayatCompleted) && (
                    <g opacity="0.95" className="animate-scaleIn">
                      <line x1="160" y1="280" x2="145" y2="190" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="190" y1="280" x2="175" y2="190" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="156" y1="265" x2="186" y2="265" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="152" y1="235" x2="182" y2="235" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="148" y1="205" x2="178" y2="205" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                    </g>
                  )}

                  {/* Bahagian Atas / Tangga Terakhir (Dibina selepas Ayat Selesai sepenuhnya) */}
                  {unlocked.ayatCompleted && (descentState === 'building_ladder' || descentState === 'descending' || descentState === 'reached_ground') && (
                    <g opacity="0.95" className="animate-scaleIn">
                      <line x1="145" y1="190" x2="125" y2="105" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="175" y1="190" x2="155" y2="105" stroke="#f59e0b" strokeWidth="6" strokeLinecap="round" />
                      <line x1="138" y1="175" x2="168" y2="175" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="133" y1="145" x2="163" y2="145" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <line x1="128" y1="115" x2="158" y2="115" stroke="#d97706" strokeWidth="4" strokeLinecap="round" />
                      <rect x="110" y="100" width="60" height="8" rx="2" fill="#b45309" />
                    </g>
                  )}

                  {/* TUAN SI MANJA */}
                  <g transform="translate(230, 310) scale(0.7)">
                    <rect x="15" y="45" width="6" height="15" fill="#f43f5e" />
                    <rect x="29" y="45" width="6" height="15" fill="#f43f5e" />
                    <rect x="12" y="60" width="10" height="5" rx="2" fill="#475569" />
                    <rect x="28" y="60" width="10" height="5" rx="2" fill="#475569" />
                    <rect x="10" y="20" width="30" height="26" rx="5" fill="#ef4444" />
                    <path d="M 10,24 Q -5,12 0,6" stroke="#fbcfe8" strokeWidth="6" strokeLinecap="round" fill="none" />
                    <path d="M 40,24 Q 55,12 50,6" stroke="#fbcfe8" strokeWidth="6" strokeLinecap="round" fill="none" />
                    <circle cx="25" cy="8" r="14" fill="#fbcfe8" />
                    <circle cx="21" cy="6" r="1.5" fill="#1e293b" />
                    <circle cx="29" cy="6" r="1.5" fill="#1e293b" />
                    <path d="M 21,11 Q 25,14 29,11" stroke="#ef4444" strokeWidth="2" fill="none" />
                    <path d="M 10,2 C 10,-8 40,-8 40,2 C 35,-2 15,-2 10,2 Z" fill="#1e293b" />
                  </g>
                </svg>

                {/* SI MANJA (Kucing oren yang boleh bergerak/beranimasi turun) */}
                <div 
                  className="absolute transition-all duration-[3000ms] ease-in-out select-none cursor-pointer"
                  style={catPositionStyle}
                  onClick={() => sfx.playMeow()}
                >
                  <svg className="w-14 h-14" viewBox="0 0 100 100">
                    <path d="M 20,60 C 10,50 5,65 12,75" stroke="#f97316" strokeWidth="8" strokeLinecap="round" fill="none" className="animate-pulse" />
                    <ellipse cx="40" cy="65" rx="20" ry="15" fill="#f97316" />
                    <ellipse cx="40" cy="65" rx="15" ry="10" fill="#fed7aa" />
                    <circle cx="30" cy="80" r="6" fill="#f97316" />
                    <circle cx="50" cy="80" r="6" fill="#f97316" />
                    <circle cx="55" cy="45" r="22" fill="#f97316" />
                    <polygon points="38,32 32,10 50,25" fill="#ea580c" />
                    <polygon points="68,34 76,12 60,26" fill="#ea580c" />
                    <polygon points="40,30 36,15 47,24" fill="#fecdd3" />
                    <polygon points="66,32 71,16 59,25" fill="#fecdd3" />
                    <ellipse cx="55" cy="50" rx="14" ry="10" fill="#fef08a" opacity="0.7"/>
                    
                    {descentState === 'reached_ground' ? (
                      <>
                        <path d="M 45,43 Q 48,39 51,43" stroke="#1e293b" strokeWidth="2.5" fill="none" />
                        <path d="M 59,43 Q 62,39 65,43" stroke="#1e293b" strokeWidth="2.5" fill="none" />
                        <path d="M 51,52 Q 55,56 59,52" stroke="#e11d48" strokeWidth="3" fill="none" />
                      </>
                    ) : (
                      <>
                        <ellipse cx="47" cy="42" rx="4" ry="5" fill="#1e293b" />
                        <ellipse cx="63" cy="42" rx="4" ry="5" fill="#1e293b" />
                        <circle cx="46" cy="40" r="1.5" fill="white" />
                        <circle cx="62" cy="40" r="1.5" fill="white" />
                        <path d="M 43,35 Q 47,33 50,37" stroke="#1e293b" strokeWidth="2" fill="none" />
                        <path d="M 67,35 Q 63,33 60,37" stroke="#1e293b" strokeWidth="2" fill="none" />
                        <path d="M 51,55 Q 55,58 59,55" stroke="#e11d48" strokeWidth="2.5" fill="none" />
                      </>
                    )}
                    <polygon points="53,49 57,49 55,52" fill="#fda4af" />
                    <line x1="33" y1="49" x2="22" y2="47" stroke="#cbd5e1" strokeWidth="1.5" />
                    <line x1="33" y1="52" x2="20" y2="54" stroke="#cbd5e1" strokeWidth="1.5" />
                    <line x1="77" y1="49" x2="88" y2="47" stroke="#cbd5e1" strokeWidth="1.5" />
                    <line x1="77" y1="52" x2="90" y2="54" stroke="#cbd5e1" strokeWidth="1.5" />
                  </svg>
                  <div className="absolute -top-7 -right-12 bg-white text-slate-900 text-[10px] font-extrabold px-1.5 py-0.5 rounded-full shadow border-2 border-slate-300 animate-bounce">
                    {descentState === 'reached_ground' ? 'Meow! 😍' : 'Niau! 😿'}
                  </div>
                </div>
              </div>

              {/* Panel Papan Tanda Kanan */}
              <div className="w-full md:w-2/5 flex flex-col gap-4 justify-center items-center">
                <h3 className="text-sm font-bold text-slate-400 uppercase tracking-widest text-center mb-1">Papan Aktiviti Utama</h3>
                
                {/* 1. Perkataan */}
                <button
                  onClick={() => { sfx.playClick(); setScreen(2); }}
                  disabled={!unlocked.perkataan || unlocked.ayatCompleted}
                  className={`w-full max-w-xs px-6 py-4 rounded-2xl font-black text-lg transition-all duration-300 flex items-center justify-between border-b-8 active:border-b-2 shadow-lg ${
                    screen === 1 
                      ? 'bg-gradient-to-r from-amber-500 to-amber-600 text-slate-950 border-amber-800 animate-pulse scale-105 hover:brightness-110'
                      : unlocked.perkataan 
                        ? 'bg-amber-800/40 text-amber-300 border-amber-950 opacity-60 hover:opacity-100 cursor-pointer'
                        : 'bg-slate-800 text-slate-600 border-slate-950 cursor-not-allowed opacity-40'
                  }`}
                >
                  <span className="flex items-center gap-2">
                    <span className="text-2xl">📝</span>
                    <span>1. PERKATAAN</span>
                  </span>
                  {unlocked.frasa ? (
                    <span className="bg-emerald-500 text-slate-950 text-xs px-2 py-1 rounded-full font-bold">LULUS ✔</span>
                  ) : screen === 1 ? (
                    <span className="bg-rose-500 text-white text-xs px-2.5 py-1 rounded-full font-bold animate-ping">MULA 🌟</span>
                  ) : null}
                </button>

                {/* 2. Frasa */}
                <button
                  onClick={() => { sfx.playClick(); setScreen(5); }}
                  disabled={!unlocked.frasa || unlocked.ayatCompleted}
                  className={`w-full max-w-xs px-6 py-4 rounded-2xl font-black text-lg transition-all duration-300 flex items-center justify-between border-b-8 active:border-b-2 shadow-lg ${
                    screen === 4 
                      ? 'bg-gradient-to-r from-indigo-500 to-indigo-600 text-white border-indigo-800 animate-pulse scale-105 hover:brightness-110'
                      : unlocked.frasa 
                        ? 'bg-indigo-800/40 text-indigo-300 border-indigo-950 opacity-60 hover:opacity-100 cursor-pointer'
                        : 'bg-slate-800 text-slate-600 border-slate-950 cursor-not-allowed opacity-40'
                  }`}
                >
                  <span className="flex items-center gap-2">
                    <span className="text-2xl">🧩</span>
                    <span>2. FRASA</span>
                  </span>
                  {unlocked.ayat ? (
                    <span className="bg-emerald-500 text-slate-950 text-xs px-2 py-1 rounded-full font-bold">LULUS ✔</span>
                  ) : screen === 4 ? (
                    <span className="bg-rose-500 text-white text-xs px-2.5 py-1 rounded-full font-bold animate-ping">MULA 🌟</span>
                  ) : null}
                </button>

                {/* 3. Ayat */}
                <button
                  onClick={() => { sfx.playClick(); setScreen(7); }}
                  disabled={!unlocked.ayat || unlocked.ayatCompleted}
                  className={`w-full max-w-xs px-6 py-4 rounded-2xl font-black text-lg transition-all duration-300 flex items-center justify-between border-b-8 active:border-b-2 shadow-lg ${
                    screen === 6 && !unlocked.ayatCompleted
                      ? 'bg-gradient-to-r from-emerald-500 to-emerald-600 text-slate-950 border-emerald-800 animate-pulse scale-105 hover:brightness-110'
                      : unlocked.ayat 
                        ? 'bg-emerald-800/40 text-emerald-300 border-emerald-950 opacity-60 hover:opacity-100 cursor-pointer'
                        : 'bg-slate-800 text-slate-600 border-slate-950 cursor-not-allowed opacity-40'
                  }`}
                >
                  <span className="flex items-center gap-2">
                    <span className="text-2xl">🗣️</span>
                    <span>3. AYAT</span>
                  </span>
                  {screen === 6 && !unlocked.ayatCompleted ? (
                    <span className="bg-rose-500 text-white text-xs px-2.5 py-1 rounded-full font-bold animate-ping">MULA 🌟</span>
                  ) : null}
                </button>
              </div>
            </div>
          )}

          {/* SKRIN 2: SEBUT PERKATAAN */}
          {screen === 2 && (
            <div className="flex-1 flex flex-col items-center justify-between gap-6">
              <div className="text-center">
                <span className="text-xs uppercase tracking-widest text-rose-400 font-extrabold bg-rose-500/10 px-3 py-1 rounded-full">Aktiviti 1A - Sebut Perkataan</span>
                <h2 className="text-lg md:text-xl font-bold mt-2 text-slate-200">Tekan setiap butang berwarna-warni di bawah untuk mendengar sebutan</h2>
              </div>

              {/* Grid 5 Butang Sebutan */}
              <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4 w-full max-w-4xl py-2">
                {wordsSkrin2.map((item) => (
                  <button
                    key={item.id}
                    onClick={() => handleWordClickSkrin2(item)}
                    className={`${item.bg} relative p-4 rounded-2xl transition-all duration-300 hover:scale-105 active:scale-95 flex flex-col items-center justify-between gap-3 text-slate-950 border-b-8 border-slate-950/40 h-44 shadow-xl group`}
                  >
                    {clickedWords[item.id] && (
                      <span className="absolute top-2 right-2 bg-slate-950 text-white text-[10px] px-1.5 py-0.5 rounded-md font-black animate-scaleIn">
                        DENGAR ✔
                      </span>
                    )}
                    
                    {item.isTaman ? (
                      <div className="bg-white/80 p-2 rounded-xl border-2 border-slate-900/10 shadow-sm mt-1">
                        <svg className="w-16 h-12" viewBox="0 0 80 50">
                          <circle cx="65" cy="12" r="6" fill="#facc15" />
                          <circle cx="15" cy="35" r="15" fill="#22c55e" />
                          <rect x="18" y="38" width="55" height="12" fill="#22c55e" />
                          <path d="M 45,15 L 65,38" stroke="#ef4444" strokeWidth="4" strokeLinecap="round" />
                          <line x1="45" y1="15" x2="45" y2="38" stroke="#64748b" strokeWidth="3" />
                          <line x1="15" y1="18" x2="10" y2="38" stroke="#475569" strokeWidth="1.5" />
                          <line x1="15" y1="18" x2="20" y2="38" stroke="#475569" strokeWidth="1.5" />
                          <rect x="8" y="35" width="14" height="2.5" fill="#b45309" />
                        </svg>
                      </div>
                    ) : (
                      <span className="text-4xl group-hover:animate-bounce mt-2">{item.icon}</span>
                    )}

                    <div className="text-center w-full">
                      <span className="text-lg font-black uppercase tracking-wider block">{item.text}</span>
                    </div>
                  </button>
                ))}
              </div>

              {/* Keluar */}
              <div className="w-full flex justify-end items-center border-t border-slate-800/80 pt-4 gap-4">
                <p className="text-xs text-slate-400 italic">Sila dengar sebutan semua 5 perkataan di atas untuk meneruskan permainan.</p>
                <button
                  onClick={() => { sfx.playClick(); setScreen(3); }}
                  disabled={!allWordsClicked}
                  className={`px-8 py-3 rounded-xl font-black flex items-center gap-2 transition-all duration-300 text-sm ${
                    allWordsClicked 
                      ? 'bg-gradient-to-r from-emerald-500 to-teal-400 text-slate-950 shadow-lg shadow-emerald-500/20 hover:scale-105 cursor-pointer'
                      : 'bg-slate-800 text-slate-500 cursor-not-allowed opacity-40'
                  }`}
                >
                  <span>SETURUSNYA</span>
                  <span className="text-lg">➡️</span>
                </button>
              </div>
            </div>
          )}

          {/* SKRIN 3: PADAN KATA KE KOTAK RAK */}
          {screen === 3 && (
            <div className="flex-1 flex flex-col items-center justify-between gap-6">
              <div className="text-center">
                <span className="text-xs uppercase tracking-widest text-rose-400 font-extrabold bg-rose-500/10 px-3 py-1 rounded-full">Aktiviti 1B - Padanan Perkataan</span>
                <h2 className="text-lg md:text-xl font-bold mt-2 text-slate-200">Ketik kad untuk mendengar lisan, kemudian padankan ke laci gambar yang betul!</h2>
              </div>

              {/* Kawasan Kad Perkataan */}
              <div className="flex flex-wrap justify-center gap-3 w-full max-w-4xl p-2 bg-slate-900/60 rounded-2xl border border-slate-800">
                {wordsToMatch.map((word) => {
                  const isMatched = Object.values(boxMatches).includes(word.text);
                  const isSelected = draggedWord === word.text;
                  const isWrong = wrongMatchAnim === word.text;
                  
                  if (isMatched) return null;

                  return (
                    <button
                      key={word.text}
                      draggable
                      onDragStart={(e) => handleDragStart(e, word.text)}
                      onClick={() => {
                        sfx.playClick();
                        setDraggedWord(isSelected ? null : word.text);
                        speakMalay(word.text);
                      }}
                      className={`px-5 py-3 rounded-xl text-md font-extrabold uppercase tracking-widest cursor-grab active:cursor-grabbing select-none transition-all duration-300 border-2 flex items-center gap-2 ${
                        isWrong ? 'bg-rose-500 border-rose-600 animate-shake text-white' :
                        isSelected 
                          ? 'bg-amber-400 border-amber-500 text-slate-950 scale-105 shadow-lg shadow-amber-400/20 font-black' 
                          : 'bg-slate-800 hover:bg-slate-700 border-slate-700 text-slate-100 hover:scale-102'
                      }`}
                    >
                      <span>🔊</span>
                      <span>{word.text}</span>
                    </button>
                  );
                })}
                {Object.values(boxMatches).every(v => v !== null) && (
                  <p className="text-emerald-400 font-extrabold text-lg animate-pulse py-2">Semua padanan selesai! Mengagumkan!</p>
                )}
              </div>

              {/* Rak Kotak Gambar */}
              <div className="w-full max-w-4xl bg-amber-950/20 rounded-2xl border-4 border-amber-900/40 p-4 md:p-6 relative">
                <div className="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6 relative z-10">
                  {boxesSkrin3.map((box) => {
                    const matchedWord = boxMatches[box.id];
                    return (
                      <div
                        key={box.id}
                        onDragOver={(e) => e.preventDefault()}
                        onDrop={() => handleDrop(box.id)}
                        onClick={() => handleBoxClickMatch(box.id)}
                        className={`border-2 border-dashed rounded-xl p-4 flex flex-col items-center justify-between gap-3 transition-all duration-300 min-h-28 ${
                          matchedWord 
                            ? 'bg-emerald-500/20 border-emerald-500/80 text-emerald-300 shadow-md shadow-emerald-500/10' 
                            : 'bg-slate-900/80 hover:bg-slate-900 border-slate-700 cursor-pointer hover:border-amber-500'
                        }`}
                      >
                        <div className="flex items-center justify-center w-full flex-1">
                          <span className="text-5xl animate-pulse">{box.icon}</span>
                        </div>
                        
                        <div className="w-full text-center">
                          {matchedWord ? (
                            <div className="bg-emerald-500 text-slate-950 font-black uppercase text-xs py-1.5 rounded-lg border-b-4 border-emerald-700 animate-scaleIn">
                              ✔ {matchedWord}
                            </div>
                          ) : (
                            <span className="text-[10px] text-slate-500 uppercase tracking-widest font-black block">Tap Untuk Padan</span>
                          )}
                        </div>
                      </div>
                    );
                  })}
                </div>
                <div className="w-full h-4 bg-amber-900 rounded-lg mt-4 shadow-md"></div>
              </div>

              <p className="text-xs text-slate-400 italic text-center">
                *Tip Mudah Alih: Klik pada kad perkataan di atas, kemudian klik pada laci bergambar yang sepadan di bawah.
              </p>
            </div>
          )}

          {/* SKRIN 5: SUSUN SUAI FRASA (GAMBAR 3D ISOMETRIK & REKA LETAK GRID PRESTIJ) */}
          {screen === 5 && (
            <div className="flex-1 flex flex-col items-center justify-between gap-6">
              <div className="text-center">
                <span className="text-xs uppercase tracking-widest text-indigo-400 font-extrabold bg-indigo-500/10 px-3 py-1 rounded-full border border-indigo-500/20">Aktiviti 2 - Susun Suai Frasa Kejiranan</span>
                <h2 className="text-lg md:text-xl font-bold mt-2 text-slate-200">Padankan kepingan frasa dengan bantuan gambar 3D Isometrik di bawah!</h2>
              </div>

              {/* Reka Letak Kotak Sasaran Secara Grid Kemas, Tersusun & Berdimensi */}
              <div className="w-full max-w-4xl p-4 bg-slate-900/50 border-2 border-slate-800 rounded-3xl shadow-inner">
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                  {puzzleSlots.map((slot) => {
                    const isMatched = puzzleMatches[slot.id];
                    const isSelectedForDrop = selectedPuzzlePiece !== null && !isMatched;
                    const matchedPiece = puzzlePieces.find(p => p.id === slot.id);
                    
                    return (
                      <button
                        key={slot.id}
                        onClick={() => placePuzzlePiece(slot.id)}
                        className={`p-3 rounded-2xl border-2 transition-all duration-300 flex flex-col items-center gap-3 shadow-lg select-none w-full ${
                          isMatched 
                            ? 'bg-emerald-500/20 border-emerald-500 text-emerald-300 scale-102'
                            : isSelectedForDrop
                              ? 'bg-indigo-500/20 border-indigo-400 text-indigo-300 animate-pulse border-dashed scale-102'
                              : 'bg-slate-950/90 border-slate-800 hover:border-indigo-500 text-slate-400'
                        }`}
                      >
                        {/* Ilustrasi Grafik Tersuai 3D Vektor */}
                        <div className="bg-slate-950/40 p-1 rounded-xl shadow-md w-full flex items-center justify-center overflow-hidden border border-slate-800">
                          {slot.hintIcon}
                        </div>

                        {/* Tajuk Kawasan */}
                        <div className="flex items-center gap-1.5 mt-1 w-full justify-center">
                          <span className="text-xs font-black uppercase tracking-wider text-slate-300">
                            {isMatched ? matchedPiece.phrase : slot.label}
                          </span>
                          {!isMatched && <span className="text-indigo-400 font-bold">❓</span>}
                        </div>
                        
                        {/* Ruang Input Status */}
                        <div className="w-full text-center">
                          {isMatched ? (
                            <span className="bg-emerald-500 text-slate-950 px-3 py-1 rounded-lg text-[10px] tracking-wider font-black block uppercase shadow-md border-b-2 border-emerald-700 animate-scaleIn">
                              ✔ PADANAN SELESAI
                            </span>
                          ) : (
                            <span className="text-[10px] text-indigo-400 bg-indigo-500/10 border border-indigo-500/30 px-2 py-0.5 rounded-md font-bold italic block">
                              Sentuh Untuk Letak
                            </span>
                          )}
                        </div>
                      </button>
                    );
                  })}
                </div>
              </div>

              {/* Kepingan Pilihan Jawapan Frasa */}
              <div className="flex flex-wrap justify-center gap-3 w-full max-w-4xl p-3 bg-slate-900/80 rounded-2xl border border-slate-800 shadow-inner">
                {puzzlePieces.map((p) => {
                  const isMatched = Object.values(puzzleMatches).includes(p.id);
                  const isSelected = selectedPuzzlePiece === p.id;
                  const isWrong = wrongMatchAnim === p.id;

                  if (isMatched) return null;

                  return (
                    <button
                      key={p.id}
                      onClick={() => selectPuzzlePiece(p.id)}
                      className={`px-5 py-3 rounded-xl text-sm font-black border-2 transition-all duration-300 uppercase tracking-widest h-12 flex items-center justify-center gap-2 ${
                        isWrong ? 'bg-rose-500 border-rose-600 animate-shake text-white' :
                        isSelected 
                          ? 'bg-indigo-500 border-indigo-400 text-white scale-105 shadow-lg shadow-indigo-500/30'
                          : 'bg-slate-800 hover:bg-slate-700 border-slate-700 text-slate-100 hover:scale-102'
                      }`}
                    >
                      🧩 {p.phrase}
                    </button>
                  );
                })}
                {Object.values(puzzleMatches).every(v => v !== null) && (
                  <p className="text-emerald-400 font-extrabold text-md py-2 animate-pulse">Hebat, semua frasa sudah berjaya diselesaikan!</p>
                )}
              </div>
            </div>
          )}

          {/* SKRIN 7: BACA AYAT & MERAKAM */}
          {screen === 7 && (
            <div className="flex-1 flex flex-col items-center justify-between gap-6">
              <div className="text-center w-full">
                <span className="text-xs uppercase tracking-widest text-rose-400 font-extrabold bg-rose-500/10 px-3 py-1 rounded-full">Aktiviti 3 - Pembacaan Mekanis Ayat</span>
                <h2 className="text-lg md:text-xl font-bold mt-2 text-slate-200">Latih membaca dengan betul, kemudian rakam suara anda!</h2>
              </div>

              {/* Grid Senarai Ayat */}
              <div className="flex flex-col gap-2.5 w-full max-w-3xl">
                {sentencesSkrin7.map((item, index) => {
                  const isSelected = selectedSentence === index;
                  return (
                    <div
                      key={index}
                      onClick={() => {
                        sfx.playClick();
                        setSelectedSentence(index);
                        speakMalay(item);
                      }}
                      className={`w-full p-4 rounded-xl border transition-all duration-300 flex items-center justify-between gap-4 cursor-pointer ${
                        isSelected 
                          ? 'bg-emerald-500/20 border-emerald-500 text-emerald-100 scale-101 shadow-lg shadow-emerald-500/5' 
                          : 'bg-slate-900 hover:bg-slate-900/60 border-slate-800 text-slate-300'
                      }`}
                    >
                      <div className="flex items-center gap-4">
                        <span className="w-7 h-7 rounded-full bg-slate-800 text-slate-400 border border-slate-700 flex items-center justify-center text-xs font-black">
                          {index + 1}
                        </span>
                        <p className="text-sm md:text-base font-bold tracking-wide">{item}</p>
                      </div>
                      <span className={`text-xl p-1 rounded-lg ${isSelected ? 'bg-emerald-500 text-slate-950 animate-bounce' : 'bg-slate-800 text-slate-500'}`}>
                        🔊
                      </span>
                    </div>
                  );
                })}
              </div>

              {/* Panel Mikrofon Dan Rakaman */}
              <div className="w-full max-w-3xl border-t border-slate-800/80 pt-4 flex flex-col md:flex-row items-center justify-between gap-4">
                <div className="flex items-center gap-3">
                  <div className={`relative w-12 h-12 rounded-full border-2 flex items-center justify-center transition-all duration-300 ${
                    isRecording ? 'bg-red-500/20 border-red-500 animate-pulse' : 'bg-slate-800 border-slate-700'
                  }`}>
                    <span className={`text-xl ${isRecording ? 'animate-bounce' : ''}`}>🎙️</span>
                    {isRecording && (
                      <span className="absolute -top-1 -right-1 w-3.5 h-3.5 bg-red-500 rounded-full border-2 border-slate-900 animate-ping"></span>
                    )}
                  </div>
                  
                  <div>
                    <p className="text-xs text-slate-400 font-bold uppercase tracking-wider">Status Rakaman Suara</p>
                    <p className={`text-sm font-black ${isRecording ? 'text-red-500' : recordingDone ? 'text-emerald-400' : 'text-slate-500'}`}>
                      {isRecording ? `SEDANG MERAKAM (${recordingTimer}s)...` : recordingDone ? 'RAKAMAN SUARA DISIMPAN' : 'BELUM DIRAKAM'}
                    </p>
                  </div>
                </div>

                <div className="flex items-center gap-2">
                  <button
                    onClick={toggleRecording}
                    className={`px-5 py-3 rounded-xl font-black text-xs md:text-sm transition-all duration-300 flex items-center gap-2 border-b-4 active:border-b-0 ${
                      isRecording 
                        ? 'bg-rose-600 hover:bg-rose-500 text-white border-rose-900' 
                        : 'bg-red-500 hover:bg-red-400 text-slate-950 border-red-700 shadow-md shadow-red-500/15'
                    }`}
                  >
                    <span>{isRecording ? '⏹️ HENTI' : '🎙️ RAKAM BACAAN'}</span>
                  </button>

                  <button
                    onClick={handleHantarSkrin7}
                    disabled={!recordingDone}
                    className={`px-5 py-3 rounded-xl font-black text-xs md:text-sm transition-all duration-300 flex items-center gap-2 border-b-4 active:border-b-0 ${
                      recordingDone 
                        ? 'bg-emerald-500 hover:bg-emerald-400 text-slate-950 border-emerald-700 shadow-md shadow-emerald-500/20' 
                        : 'bg-slate-800 text-slate-600 border-slate-950 cursor-not-allowed opacity-50'
                    }`}
                  >
                    <span>📤 HANTAR RAKAMAN</span>
                  </button>
                </div>
              </div>
            </div>
          )}

          {/* SKRIN 8: PENGAKHIRAN MENANG (SI MANJA GEMBIRA DIPELUK) */}
          {screen === 8 && (
            <div className="flex-1 flex flex-col items-center justify-between gap-6 py-4">
              <div className="text-center">
                <span className="text-xs uppercase tracking-widest text-emerald-400 font-extrabold bg-emerald-500/10 px-4 py-1.5 rounded-full border border-emerald-500/20 animate-pulse">
                  Misi Menyelamat Berhasil! 🎉
                </span>
                <h2 className="text-2xl md:text-3xl font-black mt-4 bg-gradient-to-r from-amber-300 to-emerald-400 bg-clip-text text-transparent">
                  SI MANJA BERJAYA DISELAMATKAN!
                </h2>
                <p className="text-slate-400 text-xs md:text-sm mt-1 max-w-lg mx-auto">
                  Terima kasih murid budiman! Anda telah membolehkan Si Manja turun menuruni tangga dan kembali ke pangkuan tuannya.
                </p>
              </div>

              {/* Visual Budi Memeluk Si Manja Kucing */}
              <div className="relative w-64 h-64 md:h-72 bg-gradient-to-tr from-emerald-500/10 to-teal-400/20 rounded-full border border-emerald-500/30 flex items-center justify-center p-4 shadow-2xl animate-pulse">
                <svg viewBox="0 0 100 100" className="w-full h-full select-none">
                  <circle cx="50" cy="55" r="28" fill="#e2e8f0" stroke="#94a3b8" strokeWidth="1.5" />
                  <rect x="35" y="40" width="30" height="22" rx="6" fill="#1e293b" />
                  <ellipse cx="44" cy="51" rx="4.5" ry="3.5" fill="#38bdf8" />
                  <ellipse cx="56" cy="51" rx="4.5" ry="3.5" fill="#38bdf8" />
                  <path d="M 46,56 Q 50,59 54,56" stroke="#38bdf8" strokeWidth="2.5" fill="none" />
                  <ellipse cx="50" cy="68" rx="16" ry="12" fill="#f97316" />
                  <circle cx="58" cy="64" r="10" fill="#f97316" />
                  <polygon points="50,58 48,48 55,54" fill="#ea580c" />
                  <polygon points="64,58 68,48 60,54" fill="#ea580c" />
                  <path d="M 54,63 Q 56,61 58,63" stroke="#1e293b" strokeWidth="1.5" fill="none" />
                  <path d="M 60,63 Q 62,61 64,63" stroke="#1e293b" strokeWidth="1.5" fill="none" />
                  <path d="M 57,66 Q 58,67 59,66" stroke="#fda4af" strokeWidth="1" fill="none" />
                  <path d="M 28,58 Q 50,72 58,70" stroke="#cbd5e1" strokeWidth="6" strokeLinecap="round" fill="none" />
                  <path d="M 72,58 Q 50,72 42,70" stroke="#cbd5e1" strokeWidth="6" strokeLinecap="round" fill="none" />
                </svg>

                <span className="absolute top-8 left-10 text-2xl animate-bounce" style={{ animationDelay: '0.2s' }}>❤️</span>
                <span className="absolute top-14 right-10 text-xl animate-bounce" style={{ animationDelay: '0.5s' }}>💖</span>
                <span className="absolute bottom-12 left-12 text-lg animate-bounce" style={{ animationDelay: '0.8s' }}>✨</span>
              </div>

              {/* Butang Main Semula */}
              <button
                onClick={() => {
                  sfx.playClick();
                  setUnlocked({ perkataan: true, frasa: false, ayat: false, ayatCompleted: false });
                  setClickedWords({});
                  setBoxMatches({
                    surau: null, bumbung: null, lorong: null, warung: null, jambatan: null, pagar: null
                  });
                  setPuzzleMatches({
                    'rumah-teres': null,
                    'jiran-baharu': null,
                    'hormati-jiran': null,
                    'sangat-rajin': null,
                    'beramah-mesra': null
                  });
                  setSelectedSentence(null);
                  setRecordingDone(false);
                  setDescentState('idle');
                  setScreen(1);
                }}
                className="px-8 py-4 rounded-2xl font-black text-md bg-gradient-to-r from-rose-500 via-orange-500 to-amber-500 text-slate-950 hover:brightness-110 transition-all duration-300 border-b-8 border-rose-950 active:border-b-0 shadow-lg shadow-rose-500/20 hover:scale-105"
              >
                🎮 MAIN SEMULA PERMAINAN
              </button>
            </div>
          )}

        </div>

        {/* PANEL KANAN: BUDI THE ROBOT & KOTAK ARAHAN */}
        <div className="w-full lg:w-80 flex flex-col justify-between items-center gap-4 bg-slate-950/60 border-2 border-slate-800/80 rounded-3xl p-5 md:p-6 shadow-2xl relative">
          
          <div className="flex flex-col items-center gap-3">
            <h3 className="text-xs font-black uppercase tracking-widest text-slate-500">Guru Pendamping</h3>
            
            {/* Robot SVG */}
            <div className="w-24 h-24 md:w-32 md:h-32 relative select-none" onClick={triggerBudiVoiceCurrentScreen}>
              <svg viewBox="0 0 100 100" className="w-full h-full">
                <line x1="50" y1="20" x2="50" y2="10" stroke="#3b82f6" strokeWidth="3.5" className={budiSpeaking ? 'animate-pulse' : ''} />
                <circle cx="50" cy="8" r="4.5" fill="#ef4444" className={budiSpeaking ? 'animate-ping' : ''} />
                
                <rect x="23" y="32" width="6" height="12" rx="2.5" fill="#64748b" />
                <rect x="71" y="32" width="6" height="12" rx="2.5" fill="#64748b" />

                <rect x="27" y="22" width="46" height="34" rx="10" fill="#f1f5f9" stroke="#94a3b8" strokeWidth="2" />
                <rect x="33" y="27" width="34" height="23" rx="6" fill="#1e293b" />
                
                <ellipse cx="43" cy="36" rx="4.5" ry="4" fill="#38bdf8" className={budiSpeaking ? 'animate-pulse' : ''} />
                <ellipse cx="57" cy="36" rx="4.5" ry="4" fill="#38bdf8" className={budiSpeaking ? 'animate-pulse' : ''} />
                <circle cx="43" cy="35" r="1.5" fill="white" />
                <circle cx="57" cy="35" r="1.5" fill="white" />

                {budiSpeaking ? (
                  <ellipse cx="50" cy="45" rx="3.5" ry="2.5" fill="#38bdf8" />
                ) : (
                  <path d="M 45,44 Q 50,47 55,44" stroke="#38bdf8" strokeWidth="2.5" fill="none" strokeLinecap="round" />
                )}

                <rect x="35" y="56" width="30" height="28" rx="8" fill="#e2e8f0" stroke="#cbd5e1" strokeWidth="2" />
                <rect x="41" y="61" width="18" height="10" rx="3" fill="#cbd5e1" />
                <text x="50" y="69" fill="#1e293b" fontSize="7" fontWeight="bold" textAnchor="middle">BUDI</text>

                <path d="M 32,60 Q 20,68 24,78" stroke="#cbd5e1" strokeWidth="4.5" strokeLinecap="round" fill="none" />
                <path d="M 68,60 Q 80,68 76,78" stroke="#cbd5e1" strokeWidth="4.5" strokeLinecap="round" fill="none" className={budiSpeaking ? 'animate-wiggle' : ''} />

                <rect x="40" y="84" width="8" height="6" rx="2" fill="#64748b" />
                <rect x="52" y="84" width="8" height="6" rx="2" fill="#64748b" />
              </svg>

              {budiSpeaking && (
                <span className="absolute top-0 right-0 flex h-3 w-3">
                  <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-rose-400 opacity-75"></span>
                  <span className="relative inline-flex rounded-full h-3 w-3 bg-rose-500"></span>
                </span>
              )}
            </div>

            <span className="text-sm font-black tracking-wide text-indigo-400 uppercase">Cikgu Robot Budi</span>
          </div>

          {/* Dialog Bubble */}
          <div className="w-full bg-slate-900 border border-slate-800 p-4 rounded-2xl relative shadow-md flex-1 flex flex-col justify-between">
            <div className="absolute -top-2.5 left-1/2 transform -translate-x-1/2 w-0 h-0 border-l-[10px] border-l-transparent border-r-[10px] border-r-transparent border-b-[10px] border-b-slate-900"></div>
            
            <div className="flex-1 flex items-center justify-center">
              <p className="text-xs md:text-sm text-slate-200 text-center font-semibold leading-relaxed">
                "{speechBubbleText}"
              </p>
            </div>

            <button
              onClick={triggerBudiVoiceCurrentScreen}
              className="mt-3 w-full py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 hover:border-slate-600 text-[10px] uppercase font-black tracking-widest text-slate-300 transition-all flex items-center justify-center gap-1.5 active:scale-95"
            >
              <span>🔊 SEBUT SEMULA</span>
            </button>
          </div>

          <div className="w-full bg-slate-900/40 p-3 rounded-xl border border-slate-800 text-[11px] text-slate-400 flex flex-col gap-1 select-none">
            <span className="font-bold text-slate-300 text-xs uppercase mb-0.5">💡 Catatan Aktiviti</span>
            <span>• <strong>Sebutan Mekanis:</strong> Murid dibimbing membaca dengan lancar menggunakan bantuan grafik pemahaman tinggi.</span>
            <span>• Penggunaan audio sintetik membantu mengukuhkan fonem bahasa Melayu.</span>
          </div>

        </div>

      </main>

      {/* DISIMPAN DIALOG MODAL */}
      {showRecordingModal && (
        <div className="fixed inset-0 bg-slate-950/80 backdrop-blur-md z-50 flex items-center justify-center p-4 animate-fadeIn">
          <div className="bg-slate-900 border-2 border-emerald-500 p-6 rounded-3xl max-w-sm w-full text-center shadow-2xl flex flex-col items-center gap-4 animate-scaleIn">
            <div className="w-16 h-16 bg-emerald-500/10 rounded-full border-2 border-emerald-500 flex items-center justify-center text-3xl animate-bounce">
              📤
            </div>
            <h3 className="text-lg font-black text-slate-100">Menghantar Rakaman Suara</h3>
            <p className="text-xs text-slate-400 leading-relaxed">
              Tahniah! Rakaman suara pembacaan mekanis anda telah dihantar ke sistem guru.
            </p>
            <div className="w-full bg-slate-800 h-2 rounded-full overflow-hidden">
              <div className="bg-emerald-500 h-full animate-progressFill"></div>
            </div>
            <span className="text-xs text-emerald-400 font-extrabold uppercase animate-pulse">KEMBALI KE POKOK...</span>
          </div>
        </div>
      )}

      {/* FOOTER */}
      <footer className="w-full max-w-6xl px-4 py-2 mt-4 text-center border-t border-slate-800 z-10">
        <p className="text-[10px] text-slate-500 font-medium">
          Aplikasi Interaktif Selamatkan Si Manja © 2026. Berdasarkan Standard Kurikulum Bahasa Melayu KPM.
        </p>
      </footer>
    </div>
  );
}