import React, { useState, useEffect, useRef } from 'react';
import { 
  Plus, 
  Trash2, 
  Copy, 
  Download, 
  History, 
  Sparkles, 
  Edit, 
  Moon, 
  Sun, 
  Check, 
  RefreshCw, 
  BookOpen, 
  Tag, 
  FileText, 
  X,
  Share2,
  AlertCircle,
  Database,
  CloudLightning,
  User,
  Instagram,
  Facebook,
  Video,
  ThumbsUp,
  MessageCircle,
  Bookmark,
  Send,
  Sliders,
  CheckCircle2,
  Cpu,
  CornerDownRight,
  HelpCircle
} from 'lucide-react';

import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  getFirestore, 
  doc, 
  setDoc, 
  addDoc, 
  updateDoc, 
  deleteDoc, 
  onSnapshot, 
  collection 
} from 'firebase/firestore';

const STORAGE_KEYS = {
  DARK_MODE: 'caption_dark_mode'
};

const getTodayIndonesian = () => {
  const days = ['MINGGU', 'SENIN', 'SELASA', 'RABU', 'KAMIS', 'JUMAT', 'SABTU'];
  const months = [
    'JANUARI', 'FEBRUARI', 'MARET', 'APRIL', 'MEI', 'JUNI',
    'JULI', 'AGUSTUS', 'SEPTEMBER', 'OKTOBER', 'NOVEMBER', 'DESEMBER'
  ];
  const today = new Date();
  const dayName = days[today.getDay()];
  const date = today.getDate();
  const monthName = months[today.getMonth()];
  const year = today.getFullYear();
  return `${dayName}, ${date} ${monthName} ${year}`;
};

const FIELD_DEFAULTS = {
  tanggal: getTodayIndonesian(),
  lokasi: 'Jl Eka Nusa III No 11',
  organisasi: 'SPPG Pangkalan Mansyur 3',
  kutipan: 'Gizi yang baik hari ini adalah investasi bagi generasi Indonesia yang sehat, cerdas, dan berdaya saing di masa depan.',
  fakta_kesehatan: 'Kurangnya pemenuhan gizi seimbang dapat mempengaruhi konsentrasi belajar anak di sekolah.',
  tips_kesehatan: 'Pilihlah piring makan dengan porsi setengah sayur & buah, seperempat karbohidrat, dan seperempat lauk pauk.',
  topik: 'Generasi Emas 2045',
  nama_acara: 'Sosialisasi Gizi Sehat Terpadu'
};

const DEFAULT_HASHTAGS = [
  '#MakanGratisBergizi',
  '#BadanGiziNasional',
  '#SPPG',
  '#IndonesiaSehat',
  '#GenerasiEmas2045',
  '#GiziSeimbang',
  '#MakanBergiziGratis'
];

const DEFAULT_TEMPLATES = [
  {
    id: 'tpl-menu-bergizi',
    name: '🍱 Menu Makan Bergizi',
    content: `🍽️ [HOOK] MENU MAKAN GRATIS BERGIZI | {{tanggal}}

📍 DI MANA KITA HARI INI?
{{lokasi}} bersama {{organisasi}} kembali melaksanakan distribusi Menu Makan Gratis Bergizi sebagai bentuk komitmen dalam mendukung pemenuhan gizi peserta didik sesuai pedoman Badan Gizi Nasional.

🍱 MENU NUTRISI HARI INI:
{{menu}}

💡 VALUE & MANFAAT:
Setiap menu disusun berdasarkan prinsip B2SA (Beragam, Bergizi, Seimbang, dan Aman) untuk membantu memenuhi kebutuhan energi, protein, vitamin, dan mineral bagi tumbuh kembang anak.

✨ "{{kutipan}}"

👉 Mari dukung peningkatan gizi anak-anak Indonesia untuk masa depan gemilang! Komen pendapatmu tentang menu hari ini ya!

{{hashtag}}`,
    isDefault: true
  },
  {
    id: 'tpl-acara-social',
    name: '🤝 Acara Sosial Peduli Gizi',
    content: `📢 [HOOK] AKSI PEDULI SESAMA: {{nama_acara}}

Halo Teman Baik! Kami mengundang Anda untuk bergabung dalam gerakan "{{nama_acara}}" yang akan dilaksanakan pada:
📆 Tanggal: {{tanggal}}
📍 Lokasi: {{lokasi}}

💡 PROGRAM KITA:
Kegiatan ini diinisiasi oleh {{organisasi}} dengan tujuan memberikan kontribusi langsung bagi lingkungan dan kesehatan masyarakat sekitar.

💪 Mengapa ini penting? Karena pemenuhan gizi yang merata adalah kunci kemajuan bangsa kita!

👉 Klik link di bio kami untuk mendaftar sebagai relawan atau hubungi admin via DM sekarang juga! 

{{hashtag}}`,
    isDefault: true
  },
  {
    id: 'tpl-kampanye-kesehatan',
    name: '💡 Kampanye Pola Hidup Sehat',
    content: `🌱 [HOOK] PENTINGNYA GIZI SEIMBANG UNTUK MASA DEPAN!

Tahukah Kamu? {{fakta_kesehatan}}

Untuk mewujudkan {{topik}}, penting bagi kita mengonsumsi makanan yang bernilai gizi tinggi secara konsisten. Yuk ikuti tips berikut:
📌 {{tips_kesehatan}}

Ayo dukung generasi sehat berprestasi mulai hari ini dengan menjaga piring makan kita! 🥦🍽️

👉 Jangan lupa SAVE postingan ini untuk contekan porsi makan sehatmu, dan SHARE ke teman terdekatmu!

{{hashtag}}`,
    isDefault: true
  }
];

const TEST_DATA = {
  templateId: 'tpl-menu-bergizi',
  fields: {
    tanggal: 'JUMAT, 17 JULI 2026',
    lokasi: 'SPPG Pangkalan Mansyur III',
    organisasi: 'Yayasan Atifa Maju Mandiri',
    menu: ['Nasi Putih', 'Sup Bakso Ayam', 'Tempe Orek', 'Semangka Kuning', 'Susu Sekolah'],
    kutipan: 'Gizi yang baik hari ini adalah investasi bagi generasi Indonesia yang sehat, cerdas, dan berdaya saing di masa depan.'
  },
  hashtags: ['#MakanGratisBergizi', '#BadanGiziNasional', '#SPPG', '#IndonesiaSehat', '#GenerasiEmas2045', '#GiziSeimbang', '#MakanBergiziGratis']
};

const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

export default function App() {
  const [user, setUser] = useState(null);
  const [templates, setTemplates] = useState([]);
  const [activeTemplateId, setActiveTemplateId] = useState('');
  const [history, setHistory] = useState([]);
  const [hashtags, setHashtags] = useState([]);
  const [dbLoading, setDbLoading] = useState(true);
  
  // State platform social media
  const [activePlatform, setActivePlatform] = useState('instagram'); // instagram, tiktok, facebook
  
  // State Form Dinamis
  const [formInputs, setFormInputs] = useState({});
  const [selectedHashtags, setSelectedHashtags] = useState(DEFAULT_HASHTAGS);
  
  // UI & UX States
  const [isDarkMode, setIsDarkMode] = useState(false);
  const [toastMessage, setToastMessage] = useState(null);
  const [isTemplateModalOpen, setIsTemplateModalOpen] = useState(false);
  const [isHashtagModalOpen, setIsHashtagModalOpen] = useState(false);
  const [activeAuditTab, setActiveAuditTab] = useState('audit'); // audit, ai_optimize
  
  // State Input untuk Template Baru / Edit Template
  const [editingTemplate, setEditingTemplate] = useState(null);
  const [newTemplateName, setNewTemplateName] = useState('');
  const [newTemplateContent, setNewTemplateContent] = useState('');
  
  // State Hashtag Baru
  const [newHashtagInput, setNewHashtagInput] = useState('');

  // AI Optimizer State
  const [isAiLoading, setIsAiLoading] = useState(false);
  const [aiCustomPrompt, setAiCustomPrompt] = useState('');

  const previewRef = useRef(null);

  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Firebase auth error:", err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);

    const savedDarkMode = localStorage.getItem(STORAGE_KEYS.DARK_MODE) === 'true';
    setIsDarkMode(savedDarkMode);
    if (savedDarkMode) {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }

    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user) return;

    setDbLoading(true);

    const templatesCol = collection(db, 'artifacts', appId, 'users', user.uid, 'templates');
    const hashtagsCol = collection(db, 'artifacts', appId, 'users', user.uid, 'hashtags');
    const historyCol = collection(db, 'artifacts', appId, 'users', user.uid, 'history');

    const unsubscribeTemplates = onSnapshot(templatesCol, (snapshot) => {
      if (snapshot.empty) {
        DEFAULT_TEMPLATES.forEach(async (tpl) => {
          await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'templates', tpl.id), tpl);
        });
      } else {
        const list = [];
        snapshot.forEach((doc) => {
          list.push({ id: doc.id, ...doc.data() });
        });
        setTemplates(list);
        if (!activeTemplateId && list.length > 0) {
          setActiveTemplateId(list[0].id);
        }
      }
    }, (err) => {
      console.error("Templates subscription failed:", err);
    });

    const unsubscribeHashtags = onSnapshot(hashtagsCol, (snapshot) => {
      if (snapshot.empty) {
        DEFAULT_HASHTAGS.forEach(async (tag) => {
          const cleanId = tag.replace('#', '');
          await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'hashtags', cleanId), { name: tag });
        });
      } else {
        const list = [];
        snapshot.forEach((doc) => {
          list.push(doc.data().name);
        });
        setHashtags(list);
      }
    }, (err) => {
      console.error("Hashtags subscription failed:", err);
    });

    const unsubscribeHistory = onSnapshot(historyCol, (snapshot) => {
      const list = [];
      snapshot.forEach((doc) => {
        list.push({ id: doc.id, ...doc.data() });
      });
      list.sort((a, b) => b.createdAt - a.createdAt);
      setHistory(list);
      setDbLoading(false);
    }, (err) => {
      console.error("History subscription failed:", err);
      setDbLoading(false);
    });

    return () => {
      unsubscribeTemplates();
      unsubscribeHashtags();
      unsubscribeHistory();
    };
  }, [user]);

  useEffect(() => {
    const template = templates.find(t => t.id === activeTemplateId);
    if (template) {
      const parsedPlaceholders = parsePlaceholders(template.content);
      const initialForm = {};
      
      parsedPlaceholders.forEach(placeholder => {
        if (placeholder === 'menu') {
          initialForm[placeholder] = formInputs['menu'] || ['Nasi Putih', 'Sup Bakso Ayam', 'Tempe Orek', 'Semangka Kuning', 'Susu Sekolah'];
        } else if (placeholder !== 'hashtag') {
          initialForm[placeholder] = formInputs[placeholder] || FIELD_DEFAULTS[placeholder] || '';
        }
      });
      
      setFormInputs(initialForm);
    }
  }, [activeTemplateId, templates]);

  const toggleTheme = () => {
    const newMode = !isDarkMode;
    setIsDarkMode(newMode);
    localStorage.setItem(STORAGE_KEYS.DARK_MODE, String(newMode));
    if (newMode) {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
  };

  const triggerToast = (message, type = 'success') => {
    setToastMessage({ text: message, type });
    setTimeout(() => {
      setToastMessage(null);
    }, 3000);
  };

  const parsePlaceholders = (text) => {
    if (!text) return [];
    const regex = /\{\{([^}]+)\}\}/g;
    const matches = [];
    let match;
    while ((match = regex.exec(text)) !== null) {
      const key = match[1].trim();
      if (!matches.includes(key)) {
        matches.push(key);
      }
    }
    return matches;
  };

  const compileCaption = () => {
    const template = templates.find(t => t.id === activeTemplateId);
    if (!template) return '';

    let compiled = template.content;

    // Bersihkan trigger tag [HOOK] opsional dari tampilan final
    compiled = compiled.replace(/\[HOOK\]/gi, '');

    Object.keys(formInputs).forEach(key => {
      const placeholderStr = `{{${key}}}`;
      let value = formInputs[key];

      if (key === 'menu') {
        if (Array.isArray(value)) {
          const validItems = value.filter(item => item.trim() !== '');
          value = validItems.map(item => `  🍱 ${item}`).join('\n');
        } else {
          value = '';
        }
      }

      compiled = compiled.replaceAll(placeholderStr, value || `[Isi ${key.replace('_', ' ').toUpperCase()}]`);
    });

    const hashtagStr = selectedHashtags.join(' ');
    compiled = compiled.replaceAll('{{hashtag}}', hashtagStr || '[Pilih Hashtag]');

    return compiled;
  };

  const handleInputChange = (field, value) => {
    setFormInputs(prev => ({
      ...prev,
      [field]: value
    }));
  };

  const handleAddMenuItem = () => {
    const currentMenu = formInputs['menu'] || [];
    setFormInputs(prev => ({
      ...prev,
      menu: [...currentMenu, '']
    }));
  };

  const handleMenuValueChange = (index, value) => {
    const currentMenu = [...(formInputs['menu'] || [])];
    currentMenu[index] = value;
    setFormInputs(prev => ({
      ...prev,
      menu: currentMenu
    }));
  };

  const handleRemoveMenuItem = (index) => {
    const currentMenu = [...(formInputs['menu'] || [])];
    if (currentMenu.length <= 1) {
      currentMenu[0] = '';
    } else {
      currentMenu.splice(index, 1);
    }
    setFormInputs(prev => ({
      ...prev,
      menu: currentMenu
    }));
  };

  const toggleHashtagSelection = (hashtag) => {
    if (selectedHashtags.includes(hashtag)) {
      setSelectedHashtags(prev => prev.filter(h => h !== hashtag));
    } else {
      setSelectedHashtags(prev => [...prev, hashtag]);
    }
  };

  const injectTestData = () => {
    setActiveTemplateId(TEST_DATA.templateId);
    setFormInputs({ ...TEST_DATA.fields });
    setSelectedHashtags([...TEST_DATA.hashtags]);
    triggerToast('Data uji bawaan bermutu tinggi berhasil diisikan ke form!');
  };

  const copyToClipboard = () => {
    const textToCopy = compileCaption();
    if (!textToCopy) {
      triggerToast('Caption kosong, tidak ada yang dapat disalin!', 'error');
      return;
    }
    navigator.clipboard.writeText(textToCopy)
      .then(() => {
        triggerToast('Caption berhasil disalin ke clipboard!');
        saveToHistoryDirectly();
      })
      .catch(() => {
        triggerToast('Gagal menyalin teks.', 'error');
      });
  };

  const downloadAsTxt = () => {
    const content = compileCaption();
    if (!content) {
      triggerToast('Caption kosong, tidak ada yang dapat diunduh!', 'error');
      return;
    }
    const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    
    const template = templates.find(t => t.id === activeTemplateId);
    const fileName = `caption_${activePlatform}_${template ? template.name.toLowerCase().replace(/[^a-z0-9]/g, '_') : 'sosmed'}.txt`;
    
    link.download = fileName;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
    
    triggerToast('File .txt berhasil diunduh!');
    saveToHistoryDirectly();
  };

  const saveToHistoryDirectly = async () => {
    if (!user) return;
    const template = templates.find(t => t.id === activeTemplateId);
    if (!template) return;

    const compiledText = compileCaption();

    if (history.length > 0 && history[0].compiledText === compiledText) {
      return;
    }

    const newHistoryEntry = {
      timestamp: new Date().toLocaleString('id-ID', { hour12: false }),
      createdAt: Date.now(),
      templateId: activeTemplateId,
      templateName: template.name,
      platform: activePlatform,
      inputs: { ...formInputs },
      hashtags: [...selectedHashtags],
      compiledText: compiledText
    };

    try {
      const historyCol = collection(db, 'artifacts', appId, 'users', user.uid, 'history');
      await addDoc(historyCol, newHistoryEntry);
    } catch (err) {
      console.error("Gagal menyimpan riwayat ke database:", err);
    }
  };

  const reloadFromHistory = (entry) => {
    setActiveTemplateId(entry.templateId);
    setFormInputs(entry.inputs);
    setSelectedHashtags(entry.hashtags);
    if (entry.platform) {
      setActivePlatform(entry.platform);
    }
    triggerToast('Data riwayat berhasil dimuat kembali!');
  };

  const deleteHistoryEntry = async (id, e) => {
    e.stopPropagation();
    if (!user) return;
    try {
      await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'history', id));
      triggerToast('Riwayat berhasil dihapus.');
    } catch (err) {
      console.error("Gagal menghapus riwayat:", err);
      triggerToast('Gagal menghapus riwayat cloud.', 'error');
    }
  };

  const clearAllHistory = async () => {
    if (!user) return;
    try {
      for (const entry of history) {
        await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'history', entry.id));
      }
      triggerToast('Semua riwayat berhasil dibersihkan.');
    } catch (err) {
      console.error("Gagal menghapus semua riwayat:", err);
      triggerToast('Gagal membersihkan riwayat.', 'error');
    }
  };

  const openNewTemplateModal = () => {
    setEditingTemplate(null);
    setNewTemplateName('');
    setNewTemplateContent('');
    setIsTemplateModalOpen(true);
  };

  const openEditTemplateModal = (template) => {
    setEditingTemplate(template);
    setNewTemplateName(template.name);
    setNewTemplateContent(template.content);
    setIsTemplateModalOpen(true);
  };

  const handleSaveTemplate = async (e) => {
    e.preventDefault();
    if (!user) return;
    if (!newTemplateName.trim() || !newTemplateContent.trim()) {
      triggerToast('Nama dan isi konten template wajib diisi!', 'error');
      return;
    }

    try {
      if (editingTemplate) {
        await updateDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'templates', editingTemplate.id), {
          name: newTemplateName,
          content: newTemplateContent
        });
        triggerToast('Template berhasil diperbarui!');
      } else {
        const newId = `tpl-${Date.now()}`;
        const newTemplate = {
          name: newTemplateName,
          content: newTemplateContent,
          isDefault: false
        };
        await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'templates', newId), newTemplate);
        setActiveTemplateId(newId);
        triggerToast('Template baru berhasil disimpan ke database!');
      }
      setIsTemplateModalOpen(false);
    } catch (err) {
      console.error("Gagal menyimpan template:", err);
      triggerToast('Gagal menyimpan template ke cloud.', 'error');
    }
  };

  const handleDeleteTemplate = async (id, e) => {
    e.stopPropagation();
    if (!user) return;
    const template = templates.find(t => t.id === id);
    if (template?.isDefault) {
      triggerToast('Template bawaan sistem tidak dapat dihapus!', 'error');
      return;
    }

    try {
      await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'templates', id));
      if (activeTemplateId === id && templates.length > 1) {
        const nextActive = templates.find(t => t.id !== id);
        setActiveTemplateId(nextActive ? nextActive.id : '');
      }
      triggerToast('Template berhasil dihapus.');
    } catch (err) {
      console.error("Gagal menghapus template:", err);
    }
  };

  const handleAddHashtag = async (e) => {
    e.preventDefault();
    if (!user) return;
    let formattedHashtag = newHashtagInput.trim();
    if (!formattedHashtag) return;
    
    if (!formattedHashtag.startsWith('#')) {
      formattedHashtag = '#' + formattedHashtag;
    }

    if (hashtags.includes(formattedHashtag)) {
      triggerToast('Hashtag sudah ada di dalam koleksi!', 'error');
      return;
    }

    try {
      const cleanId = formattedHashtag.replace('#', '');
      await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'hashtags', cleanId), {
        name: formattedHashtag
      });
      setSelectedHashtags(prev => [...prev, formattedHashtag]);
      setNewHashtagInput('');
      triggerToast('Hashtag baru berhasil ditambahkan!');
    } catch (err) {
      console.error("Gagal menambahkan hashtag:", err);
    }
  };

  const handleDeleteHashtag = async (tag) => {
    if (!user) return;
    try {
      const cleanId = tag.replace('#', '');
      await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'hashtags', cleanId));
      setSelectedHashtags(prev => prev.filter(h => h !== tag));
      triggerToast('Hashtag berhasil dihapus.');
    } catch (err) {
      console.error("Gagal menghapus hashtag:", err);
    }
  };

  const runCaptionAudit = (text) => {
    if (!text) return { score: 0, items: [] };

    const items = [];
    let score = 0;

    // 1. Hook Check (First line is strong and catches attention)
    const lines = text.split('\n').filter(l => l.trim().length > 0);
    const firstLine = lines[0] || '';
    const hasHookEmoji = /[\uD800-\uDFFF\u2600-\u27BF]/g.test(firstLine);
    const hasStrongWords = /(tahukah|penting|gizi|perhatian|awas|gratis|perlu|rahasia|tips|sehat|bagaimana|mengapa)/i.test(firstLine);
    const isFirstLineShort = firstLine.length > 5 && firstLine.length <= 100;
    const passedHook = hasHookEmoji || hasStrongWords || isFirstLineShort;
    
    items.push({
      id: 'hook',
      label: 'Hook & Kalimat Pembuka',
      passed: passedHook,
      desc: passedHook 
        ? 'Bagus! Kalimat pembuka Anda memiliki daya pikat (mengandung emoji atau kata kunci penarik perhatian).' 
        : 'Saran: Tambahkan emoji pemikat atau kata kunci kuat (seperti "Tahukah Kamu?" atau "Penting!") di kalimat pertama.'
    });
    if (passedHook) score += 20;

    // 2. Readability Check (Spacing & Paragraphs)
    const paragraphsCount = lines.length;
    const blankLinesCount = text.split('\n').filter(l => l.trim().length === 0).length;
    const passedReadability = paragraphsCount > 3 && blankLinesCount >= 2;
    
    items.push({
      id: 'readability',
      label: 'Struktur & Keterbacaan',
      passed: passedReadability,
      desc: passedReadability 
        ? 'Sempurna! Teks dipecah menjadi paragraf pendek dengan spasi pemisah agar nyaman dibaca.' 
        : 'Saran: Pecah teks Anda menjadi beberapa paragraf pendek (2-3 kalimat) dan beri spasi baris kosong.'
    });
    if (passedReadability) score += 20;

    // 3. CTA Check (Action invitation)
    const hasCTA = /(klik|komen|bagikan|save|simpan|share|follow|kunjungi|hubungi|daftar|pendapat|tanya)/i.test(text);
    items.push({
      id: 'cta',
      label: 'Call To Action (CTA)',
      passed: hasCTA,
      desc: hasCTA 
        ? 'Bagus! Terdapat ajakan bertindak yang jelas bagi pembaca Anda.' 
        : 'Saran: Tambahkan instruksi seperti "Komen pendapatmu dibawah!" atau "Share ke temanmu!" di bagian akhir.'
    });
    if (hasCTA) score += 15;

    // 4. Credibility & Value (Facts/Data/Quotes)
    const hasData = /([0-9]+|persen|%|B2SA|pedoman|investasi|yayasan|sekolah|porsi)/i.test(text);
    items.push({
      id: 'value',
      label: 'Nilai & Kredibilitas Data',
      passed: hasData,
      desc: hasData 
        ? 'Sangat baik! Caption Anda mengandung data konkret, referensi ilmiah, atau standar kredibel.' 
        : 'Saran: Masukkan angka konkret, persentase, atau rujukan standar institusi resmi untuk meningkatkan kredibilitas.'
    });
    if (hasData) score += 15;

    // 5. Hashtag Quality Control
    const hashtagCount = (text.match(/#[a-zA-Z0-9_]+/g) || []).length;
    const isHashtagOptimal = hashtagCount >= 3 && hashtagCount <= 10;
    items.push({
      id: 'hashtag_opt',
      label: 'Optimalisasi Hashtag',
      passed: isHashtagOptimal,
      desc: isHashtagOptimal 
        ? `Sempurna! Jumlah hashtag saat ini (${hashtagCount}) berada pada zona optimal untuk SEO.` 
        : `Saran: Pasang sekitar 3 hingga 8 hashtag berkualitas tinggi (saat ini terdeteksi ${hashtagCount}).`
    });
    if (isHashtagOptimal) score += 15;

    // 6. Platform Suitability Length
    const textLength = text.length;
    let isLengthOptimal = false;
    let lengthDesc = '';

    if (activePlatform === 'instagram') {
      isLengthOptimal = textLength >= 300 && textLength <= 2000;
      lengthDesc = isLengthOptimal 
        ? 'Panjang optimal untuk Instagram Storytelling (300 - 2000 karakter).' 
        : 'Instagram optimal di kisaran 300-2000 karakter agar algoritma mencatat dwell-time yang tinggi.';
    } else if (activePlatform === 'tiktok') {
      isLengthOptimal = textLength <= 800;
      lengthDesc = isLengthOptimal 
        ? 'Panjang optimal untuk TikTok SEO yang instan dan ringkas (< 800 karakter).' 
        : 'TikTok menyukai deskripsi yang ringkas tapi kaya kata kunci pencarian. Kurangi teks yang terlalu bertele-tele.';
    } else { // facebook
      isLengthOptimal = textLength >= 200 && textLength <= 1500;
      lengthDesc = isLengthOptimal 
        ? 'Panjang optimal untuk interaksi beranda Facebook (200 - 1500 karakter).' 
        : 'Teks Facebook paling berkinerja pada rentang 200-1500 karakter dengan CTA link yang langsung.';
    }

    items.push({
      id: 'length',
      label: `Kesesuaian Platform (${activePlatform.toUpperCase()})`,
      passed: isLengthOptimal,
      desc: lengthDesc
    });
    if (isLengthOptimal) score += 15;

    return { score, items };
  };

  const currentCaption = compileCaption();
  const auditResult = runCaptionAudit(currentCaption);

  const handleAiOptimize = async () => {
    setIsAiLoading(true);
    try {
      const apiKey = ""; // Canvas auto-populates this in runtime.
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      const systemPrompt = `Anda adalah Spesialis Copywriting Media Sosial Kelas Dunia yang bekerja untuk Kampanye Kesehatan dan Gizi Sehat Indonesia (Badan Gizi Nasional).
Tugas Anda adalah memodifikasi dan mengoptimalkan caption draf pengguna agar memenuhi 17-Point Checklist Instagram/Social Media yang super efektif.

FORMULA WAJIB CAPTION:
Hook yang Menawan (1-3 Kalimat Awal) -> Konteks Storytelling -> Value (Fakta Ilmiah/Kredibilitas Data) -> Manfaat Nyata -> Call To Action (CTA) -> Hashtag Relevan (3-8 saja).

ATURAN STRUKTUR TEKS:
- Gunakan bahasa Indonesia yang humanis, bersahabat, profesional, positif, persuasif, dan bebas typo.
- Paragraf pendek (maksimal 2-3 kalimat per paragraf).
- Berikan baris kosong (jarak) yang jelas antar paragraf agar keterbacaan (readability) sangat nyaman di HP.
- Masukkan emoji bergizi/sehat secara estetis (jangan berlebihan).
- JANGAN mengubah nilai inti dari variabel yang sudah diisi pengguna (seperti menu makanan, nama organisasi, lokasi, tanggal, dan kutipan) melainkan poles struktur penyajiannya agar jauh lebih menarik dan menghipnotis pembaca.
- Jawab langsung dengan draf caption yang sudah rapi, jangan beri pengantar atau penutup tambahan.`;

      const userQuery = `Optimalkan caption berikut ini untuk platform ${activePlatform.toUpperCase()}.
      
DRAF CAPTION SAAT INI:
"""
${currentCaption}
"""

CATATAN TAMBAHAN DARI PENGGUNA:
${aiCustomPrompt || "Poles agar hook-nya jauh lebih memikat, tingkatkan struktur keterbacaan, dan buat CTA-nya super interaktif."}`;

      const payload = {
        contents: [{ parts: [{ text: userQuery }] }],
        systemInstruction: {
          parts: [{ text: systemPrompt }]
        }
      };

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const result = await response.json();
      const candidate = result.candidates?.[0];

      if (candidate && candidate.content?.parts?.[0]?.text) {
        const optimizedText = candidate.content.parts[0].text;
        
        // Membaca draf optimal dari AI dan memetakan ke template kustom baru agar pengguna bisa memakainya
        const newTemplateId = `tpl-ai-${Date.now()}`;
        const newTemplateName = `✨ AI Optimized (${templates.find(t => t.id === activeTemplateId)?.name || 'Custom'})`;
        
        // Menyimpan versi optimasi sebagai template kustom siap pakai
        const newTemplate = {
          id: newTemplateId,
          name: newTemplateName,
          content: optimizedText,
          isDefault: false
        };

        if (user) {
          await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'templates', newTemplateId), newTemplate);
          setActiveTemplateId(newTemplateId);
          triggerToast('AI berhasil mengoptimasi & memuat template baru ke workspace Anda!');
          setActiveAuditTab('audit');
        }
      } else {
        triggerToast('Gagal memproses respons optimasi dari AI.', 'error');
      }
    } catch (err) {
      console.error("AI Error:", err);
      triggerToast('Gagal terhubung dengan layanan AI optimasi.', 'error');
    } finally {
      setIsAiLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-stone-50 text-stone-900 dark:bg-stone-950 dark:text-stone-100 transition-colors duration-300 font-sans flex flex-col">
      
      {/* Toast Notification */}
      {toastMessage && (
        <div className={`fixed bottom-5 right-5 z-50 flex items-center gap-2 px-4 py-3 rounded-lg shadow-xl text-white transform transition-transform animate-bounce ${
          toastMessage.type === 'error' ? 'bg-rose-600' : 'bg-emerald-600'
        }`}>
          {toastMessage.type === 'error' ? <AlertCircle size={20} /> : <Check size={20} />}
          <span className="text-sm font-medium">{toastMessage.text}</span>
        </div>
      )}

      {/* Header Utama */}
      <header className="sticky top-0 z-40 bg-white/95 dark:bg-stone-900/95 border-b border-stone-200 dark:border-stone-800 backdrop-blur px-4 py-3">
        <div className="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4">
          
          <div className="flex items-center gap-2.5">
            <div className="bg-emerald-600 dark:bg-emerald-500 text-white p-2 rounded-xl shadow-md shadow-emerald-500/10">
              <Sparkles size={22} className="animate-pulse" />
            </div>
            <div>
              <div className="flex items-center gap-2">
                <h1 className="text-xl font-extrabold tracking-tight bg-gradient-to-r from-emerald-700 via-emerald-600 to-teal-600 dark:from-emerald-400 dark:to-teal-400 bg-clip-text text-transparent">
                  SosmedCaption Pro
                </h1>
                <span className="flex items-center gap-1 text-[10px] bg-emerald-100 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-400 px-2 py-0.5 rounded-full font-semibold">
                  <CloudLightning size={10} className="animate-bounce" /> Cloud Connected
                </span>
              </div>
              <p className="text-[10px] uppercase font-bold text-stone-500 dark:text-stone-400 tracking-widest leading-none mt-1">
                Optimasi Formula 17-Point Checklist
              </p>
            </div>
          </div>

          <div className="flex flex-wrap items-center gap-2">
            {/* Quick Test Button */}
            <button
              onClick={injectTestData}
              className="flex items-center gap-1.5 px-3 py-1.5 bg-amber-500 hover:bg-amber-600 active:scale-95 text-white text-xs font-bold rounded-lg shadow transition-all duration-150"
              title="Isi form instan menggunakan Data Uji bawaan"
            >
              <RefreshCw size={14} />
              <span>Gunakan Data Uji</span>
            </button>

            {/* Dark Mode Toggle */}
            <button
              onClick={toggleTheme}
              className="p-2 text-stone-600 hover:text-emerald-600 dark:text-stone-300 dark:hover:text-emerald-400 hover:bg-stone-100 dark:hover:bg-stone-800 rounded-lg transition-colors"
              aria-label="Toggle Theme"
            >
              {isDarkMode ? <Sun size={20} /> : <Moon size={20} />}
            </button>
          </div>

        </div>
      </header>

      {/* Database Connection Info Bar */}
      {user && (
        <div className="bg-emerald-50 dark:bg-emerald-950/20 border-b border-emerald-100 dark:border-emerald-900/40 text-[11px] text-emerald-800 dark:text-emerald-400 px-4 py-2">
          <div className="max-w-7xl mx-auto flex flex-col md:flex-row items-start md:items-center justify-between gap-1.5">
            <span className="flex items-center gap-1 font-medium">
              <Database size={12} /> Database Terhubung: Cloud Firestore (/artifacts/{appId}/users/{user.uid}/*)
            </span>
            <span className="flex items-center gap-1 font-mono text-[10px]">
              <User size={12} /> UID: {user.uid}
            </span>
          </div>
        </div>
      )}

      {}
      {dbLoading ? (
        <div className="flex-1 flex flex-col items-center justify-center py-20">
          <div className="w-10 h-10 border-4 border-emerald-500 border-t-transparent rounded-full animate-spin mb-4"></div>
          <p className="text-sm font-medium text-stone-500">Menghubungkan & Memuat Database Cloud...</p>
        </div>
      ) : (
        <main className="flex-1 max-w-7xl w-full mx-auto p-4 lg:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
          
          {/* KOLOM KIRI (MANAJEMEN TEMPLATE & FORM INPUT) */}
          <section className="lg:col-span-4 flex flex-col gap-6">
            
            {/* Card 1: Template Picker & Creator */}
            <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 p-4 shadow-sm">
              <div className="flex justify-between items-center mb-3">
                <div className="flex items-center gap-1.5">
                  <BookOpen size={16} className="text-emerald-600 dark:text-emerald-400" />
                  <h2 className="font-bold text-sm text-stone-800 dark:text-stone-100">Daftar Template</h2>
                </div>
                <button
                  onClick={openNewTemplateModal}
                  className="flex items-center gap-1 text-[11px] font-semibold px-2 py-1 bg-emerald-50 hover:bg-emerald-100 dark:bg-emerald-950/40 dark:hover:bg-emerald-950 text-emerald-700 dark:text-emerald-400 rounded-lg transition-colors"
                >
                  <Plus size={12} />
                  <span>Baru</span>
                </button>
              </div>

              {/* Grid List Template */}
              <div className="grid grid-cols-1 gap-2 max-h-[140px] overflow-y-auto pr-1">
                {templates.map((tpl) => {
                  const isActive = tpl.id === activeTemplateId;
                  return (
                    <div
                      key={tpl.id}
                      onClick={() => setActiveTemplateId(tpl.id)}
                      className={`group relative flex items-center justify-between p-2.5 rounded-xl border text-left cursor-pointer transition-all duration-200 ${
                        isActive 
                          ? 'bg-emerald-50/70 border-emerald-500/80 dark:bg-emerald-950/20 dark:border-emerald-500/80' 
                          : 'bg-stone-50/50 hover:bg-stone-100/50 border-stone-200 dark:bg-stone-900/30 dark:border-stone-800 dark:hover:bg-stone-800/50'
                      }`}
                    >
                      <div className="flex-1 min-w-0 pr-6">
                        <p className={`text-xs font-bold truncate ${isActive ? 'text-emerald-800 dark:text-emerald-300' : 'text-stone-700 dark:text-stone-300'}`}>
                          {tpl.name}
                        </p>
                      </div>

                      {/* Aksi Edit/Delete (hanya untuk template kustom) */}
                      <div className="absolute right-2 flex items-center gap-1 opacity-0 group-hover:opacity-100 focus-within:opacity-100 transition-opacity">
                        {!tpl.isDefault && (
                          <>
                            <button
                              onClick={(e) => {
                                e.stopPropagation();
                                openEditTemplateModal(tpl);
                              }}
                              className="p-1 hover:text-emerald-600 text-stone-400 hover:bg-white dark:hover:bg-stone-800 rounded transition-colors"
                              title="Edit template ini"
                            >
                              <Edit size={11} />
                            </button>
                            <button
                              onClick={(e) => handleDeleteTemplate(tpl.id, e)}
                              className="p-1 hover:text-rose-600 text-stone-400 hover:bg-white dark:hover:bg-stone-800 rounded transition-colors"
                              title="Hapus template ini"
                            >
                              <Trash2 size={11} />
                            </button>
                          </>
                        )}
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>

            {/* Card 2: Form Input Dinamis */}
            <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 p-4 shadow-sm flex-1 flex flex-col">
              <div className="flex items-center gap-1.5 mb-3 pb-2 border-b border-stone-100 dark:border-stone-800">
                <FileText size={16} className="text-emerald-600 dark:text-emerald-400" />
                <div>
                  <h2 className="font-bold text-sm text-stone-800 dark:text-stone-100">Atribut Caption</h2>
                  <p className="text-[10px] text-stone-400 dark:text-stone-500">Lengkapi variabel untuk mengotomasi formula</p>
                </div>
              </div>

              {/* Container Form Dinamis */}
              <div className="space-y-3.5 flex-1 overflow-y-auto pr-1 max-h-[480px]">
                {Object.keys(formInputs).length === 0 ? (
                  <div className="text-center py-6 text-xs text-stone-400 dark:text-stone-500">
                    Tidak ada placeholder dinamis yang terdeteksi di template ini.
                  </div>
                ) : (
                  Object.keys(formInputs).map((key) => {
                    if (key === 'menu') {
                      const menuItems = formInputs['menu'] || [''];
                      return (
                        <div key={key} className="space-y-2 p-3 bg-stone-50/50 dark:bg-stone-950/20 rounded-xl border border-stone-100 dark:border-stone-800">
                          <div className="flex justify-between items-center">
                            <label className="text-[10px] font-extrabold text-stone-700 dark:text-stone-300 uppercase tracking-wider flex items-center gap-1">
                              <span>🍱</span> Daftar Menu Makanan
                            </label>
                            <button
                              type="button"
                              onClick={handleAddMenuItem}
                              className="flex items-center gap-0.5 text-[10px] font-bold text-emerald-600 hover:text-emerald-700 dark:text-emerald-400 transition-colors"
                            >
                              <Plus size={10} /> Tambah
                            </button>
                          </div>
                          
                          <div className="space-y-1.5 max-h-[140px] overflow-y-auto pr-1">
                            {menuItems.map((item, idx) => (
                              <div key={idx} className="flex items-center gap-1.5">
                                <span className="text-[10px] font-bold text-stone-400 dark:text-stone-600 w-3">{idx + 1}.</span>
                                <input
                                  type="text"
                                  value={item}
                                  onChange={(e) => handleMenuValueChange(idx, e.target.value)}
                                  placeholder="Contoh: Sup Bakso Ayam"
                                  className="flex-1 text-xs px-2.5 py-1.5 bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-lg focus:outline-none focus:ring-1 focus:ring-emerald-500 focus:border-emerald-500"
                                />
                                <button
                                  type="button"
                                  onClick={() => handleRemoveMenuItem(idx)}
                                  className="p-1 text-stone-400 hover:text-rose-500 hover:bg-stone-100 dark:hover:bg-stone-800 rounded-lg transition-colors"
                                >
                                  <Trash2 size={12} />
                                </button>
                              </div>
                            ))}
                          </div>
                        </div>
                      );
                    }

                    return (
                      <div key={key} className="flex flex-col gap-1">
                        <label className="text-[10px] font-extrabold text-stone-700 dark:text-stone-300 uppercase tracking-wider flex justify-between">
                          <span>{key.replace('_', ' ')}</span>
                          {FIELD_DEFAULTS[key] && (
                            <button 
                              type="button"
                              onClick={() => handleInputChange(key, FIELD_DEFAULTS[key])}
                              className="text-[9px] text-emerald-600 dark:text-emerald-400 hover:underline capitalize font-semibold"
                            >
                              Ganti ke Bawaan
                            </button>
                          )}
                        </label>
                        {key === 'kutipan' || key === 'tips_kesehatan' || key === 'fakta_kesehatan' ? (
                          <textarea
                            rows={2}
                            value={formInputs[key]}
                            onChange={(e) => handleInputChange(key, e.target.value)}
                            placeholder={`Masukkan isi ${key}...`}
                            className="text-xs px-2.5 py-1.5 bg-stone-50/50 dark:bg-stone-950/20 border border-stone-200 dark:border-stone-800 rounded-xl focus:outline-none focus:ring-1 focus:ring-emerald-500 focus:border-emerald-500 w-full resize-none font-sans"
                          />
                        ) : (
                          <input
                            type="text"
                            value={formInputs[key]}
                            onChange={(e) => handleInputChange(key, e.target.value)}
                            placeholder={`Masukkan isi ${key}...`}
                            className="text-xs px-2.5 py-1.5 bg-stone-50/50 dark:bg-stone-950/20 border border-stone-200 dark:border-stone-800 rounded-xl focus:outline-none focus:ring-1 focus:ring-emerald-500 focus:border-emerald-500 w-full font-sans"
                          />
                        )}
                      </div>
                    );
                  })
                )}

                {/* Area Koleksi Hashtag Dinamis */}
                <div className="border-t border-stone-100 dark:border-stone-800 pt-3 mt-3">
                  <div className="flex justify-between items-center mb-1.5">
                    <label className="text-[10px] font-extrabold text-stone-700 dark:text-stone-300 uppercase tracking-wider flex items-center gap-1">
                      <Tag size={11} className="text-emerald-600" /> Pustaka Hashtag
                    </label>
                    <button
                      onClick={() => setIsHashtagModalOpen(true)}
                      className="text-[10px] font-bold text-emerald-600 hover:text-emerald-700 dark:text-emerald-400 transition-colors"
                    >
                      Kelola Koleksi
                    </button>
                  </div>

                  <div className="flex flex-wrap gap-1 max-h-[80px] overflow-y-auto pr-1">
                    {hashtags.map((tag) => {
                      const isSelected = selectedHashtags.includes(tag);
                      return (
                        <span
                          key={tag}
                          onClick={() => toggleHashtagSelection(tag)}
                          className={`text-[10px] px-2 py-0.5 rounded-full cursor-pointer select-none transition-all duration-150 border font-medium ${
                            isSelected 
                              ? 'bg-emerald-600 border-emerald-600 text-white shadow-sm shadow-emerald-500/20' 
                              : 'bg-stone-100 dark:bg-stone-800 border-stone-200 dark:border-stone-700 text-stone-600 dark:text-stone-300 hover:bg-stone-200 dark:hover:bg-stone-700'
                          }`}
                        >
                          {tag}
                        </span>
                      );
                    })}
                  </div>
                </div>

              </div>
            </div>

          </section>

          {}
          {/* KOLOM TENGAH (PREVIEW REAL-TIME BERGAYA SOSIAL MEDIA) */}
          <section className="lg:col-span-4 flex flex-col gap-6">
            
            {/* Pratinjau Caption Media Sosial */}
            <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 p-4 shadow-sm flex flex-col">
              
              {/* Tab Selector Platform */}
              <div className="grid grid-cols-3 gap-1 mb-3.5 bg-stone-100 dark:bg-stone-950 p-1 rounded-xl">
                <button
                  onClick={() => setActivePlatform('instagram')}
                  className={`flex items-center justify-center gap-1 py-1.5 rounded-lg text-xs font-bold transition-all ${
                    activePlatform === 'instagram'
                      ? 'bg-white dark:bg-stone-800 text-pink-600 dark:text-pink-400 shadow-sm'
                      : 'text-stone-500 hover:text-stone-800 dark:hover:text-stone-300'
                  }`}
                >
                  <Instagram size={14} />
                  <span>Instagram</span>
                </button>
                <button
                  onClick={() => setActivePlatform('tiktok')}
                  className={`flex items-center justify-center gap-1 py-1.5 rounded-lg text-xs font-bold transition-all ${
                    activePlatform === 'tiktok'
                      ? 'bg-white dark:bg-stone-800 text-slate-900 dark:text-white shadow-sm'
                      : 'text-stone-500 hover:text-stone-800 dark:hover:text-stone-300'
                  }`}
                >
                  <Video size={14} />
                  <span>TikTok</span>
                </button>
                <button
                  onClick={() => setActivePlatform('facebook')}
                  className={`flex items-center justify-center gap-1 py-1.5 rounded-lg text-xs font-bold transition-all ${
                    activePlatform === 'facebook'
                      ? 'bg-white dark:bg-stone-800 text-blue-600 dark:text-blue-400 shadow-sm'
                      : 'text-stone-500 hover:text-stone-800 dark:hover:text-stone-300'
                  }`}
                >
                  <Facebook size={14} />
                  <span>Facebook</span>
                </button>
              </div>

              {/* Action Toolbar */}
              <div className="flex justify-between items-center mb-3 pb-2 border-b border-stone-100 dark:border-stone-800">
                <div className="flex items-center gap-1.5">
                  <Share2 size={15} className="text-emerald-600 dark:text-emerald-400" />
                  <h3 className="font-extrabold text-xs text-stone-800 dark:text-stone-200">Pratinjau Instan</h3>
                </div>
                <div className="flex items-center gap-1.5">
                  <button
                    onClick={copyToClipboard}
                    className="flex items-center gap-1 px-2.5 py-1.5 bg-emerald-600 hover:bg-emerald-700 active:scale-95 text-white text-xs font-bold rounded-lg transition-all shadow-sm"
                  >
                    <Copy size={12} />
                    <span>Salin</span>
                  </button>
                  <button
                    onClick={downloadAsTxt}
                    className="flex items-center gap-1 px-2.5 py-1.5 bg-stone-100 hover:bg-stone-200 dark:bg-stone-800 dark:hover:bg-stone-700 active:scale-95 text-stone-700 dark:text-stone-200 text-xs font-semibold rounded-lg transition-all"
                    title="Unduh sebagai file .txt"
                  >
                    <Download size={12} />
                    <span>Unduh TXT</span>
                  </button>
                </div>
              </div>

              {/* PLATFORM SPECIFIC MOCKUP RENDERING */}
              <div className="flex-1 bg-stone-100 dark:bg-stone-950 p-3 rounded-2xl border border-stone-200 dark:border-stone-800">
                
                {activePlatform === 'instagram' && (
                  <div className="bg-white dark:bg-stone-900 rounded-xl border border-stone-200 dark:border-stone-800 shadow-sm overflow-hidden flex flex-col">
                    {/* Header Akun */}
                    <div className="flex items-center justify-between p-2.5 border-b border-stone-100 dark:border-stone-800">
                      <div className="flex items-center gap-2">
                        <div className="w-7 h-7 rounded-full bg-gradient-to-tr from-pink-500 via-red-500 to-yellow-500 p-[1.5px]">
                          <div className="w-full h-full bg-white dark:bg-stone-900 rounded-full flex items-center justify-center text-[9px] font-extrabold text-stone-800 dark:text-white">
                            SP
                          </div>
                        </div>
                        <div>
                          <p className="text-[11px] font-bold text-stone-900 dark:text-stone-100">sppg_pangkalan_mansyur3</p>
                          <p className="text-[8px] text-stone-400 leading-none">Jl Eka Nusa III No 11</p>
                        </div>
                      </div>
                      <span className="text-xs font-bold text-stone-400">•••</span>
                    </div>

                    {/* Canvas / Gambar Postingan Palsu */}
                    <div className="bg-emerald-50 dark:bg-emerald-950/20 aspect-video flex flex-col items-center justify-center border-b border-stone-100 dark:border-stone-800 p-4 text-center">
                      <div className="bg-white/80 dark:bg-stone-900/85 backdrop-blur px-3 py-2 rounded-xl shadow-sm max-w-[85%] border border-emerald-100 dark:border-emerald-900">
                        <span className="text-xs font-bold text-emerald-800 dark:text-emerald-400 tracking-wider uppercase block mb-1">
                          🍱 Menu Makan Gratis Bergizi
                        </span>
                        <p className="text-[10px] font-medium text-stone-500 leading-snug">
                          {formInputs['menu'] && Array.isArray(formInputs['menu']) ? formInputs['menu'].filter(Boolean).join(', ') : 'Nutrisi Lengkap Generasi Emas'}
                        </p>
                      </div>
                    </div>

                    {/* Footer Actions */}
                    <div className="flex justify-between items-center px-3 py-2">
                      <div className="flex items-center gap-3 text-stone-700 dark:text-stone-300">
                        <Instagram size={16} className="text-pink-500" />
                        <MessageCircle size={16} />
                        <Send size={16} />
                      </div>
                      <Bookmark size={16} />
                    </div>

                    {/* Area Caption */}
                    <div className="px-3 pb-3">
                      <p className="text-[10px] font-semibold text-stone-800 dark:text-stone-200 mb-1">
                        1,432 Likes
                      </p>
                      <div 
                        ref={previewRef}
                        className="text-[11px] text-stone-800 dark:text-stone-200 whitespace-pre-wrap font-mono leading-relaxed max-h-[160px] overflow-y-auto bg-stone-50 dark:bg-stone-950 p-2.5 rounded-lg border border-stone-200/50 dark:border-stone-800/50"
                      >
                        <span className="font-bold text-stone-900 dark:text-white mr-1.5">sppg_pangkalan_mansyur3</span>
                        {currentCaption}
                      </div>
                    </div>
                  </div>
                )}

                {activePlatform === 'tiktok' && (
                  <div className="bg-stone-900 text-white rounded-xl shadow-sm overflow-hidden relative flex flex-col h-[320px]">
                    {/* Simulator Video Background */}
                    <div className="absolute inset-0 bg-gradient-to-b from-stone-900/50 via-emerald-900/20 to-black/90 flex flex-col justify-end p-3 z-0">
                      
                      {/* Teks Deskripsi Overlay Ala Tiktok */}
                      <div className="max-w-[85%] z-10 mb-2">
                        <p className="text-xs font-bold mb-1">@sppg_pangkalan_mansyur3</p>
                        <div className="bg-black/40 backdrop-blur-sm p-2 rounded-lg border border-white/10">
                          <div className="text-[10px] text-stone-200 line-clamp-4 overflow-y-auto font-mono whitespace-pre-wrap max-h-[90px]">
                            {currentCaption}
                          </div>
                        </div>
                      </div>

                      {/* Lagu Terpilih TikTok */}
                      <div className="flex items-center gap-1.5 text-[9px] text-stone-300 font-medium z-10">
                        <span className="animate-spin text-emerald-400 text-xs">🎵</span>
                        <span>Sound Asli - SPPG Pangkalan Mansyur 3</span>
                      </div>
                    </div>

                    {/* Toolbar Kanan Khas Tiktok */}
                    <div className="absolute right-2.5 bottom-12 flex flex-col items-center gap-3.5 z-10 text-white">
                      <div className="flex flex-col items-center">
                        <div className="w-8 h-8 rounded-full bg-white border border-rose-500 flex items-center justify-center text-xs text-black font-extrabold shadow">SP</div>
                        <span className="text-[9px] mt-0.5">12.5k</span>
                      </div>
                      <div className="flex flex-col items-center">
                        <div className="w-8 h-8 rounded-full bg-stone-800/60 flex items-center justify-center text-red-500 shadow"><ThumbsUp size={14} /></div>
                        <span className="text-[9px] mt-0.5">3,450</span>
                      </div>
                      <div className="flex flex-col items-center">
                        <div className="w-8 h-8 rounded-full bg-stone-800/60 flex items-center justify-center text-white shadow"><MessageCircle size={14} /></div>
                        <span className="text-[9px] mt-0.5">232</span>
                      </div>
                      <div className="flex flex-col items-center">
                        <div className="w-8 h-8 rounded-full bg-stone-800/60 flex items-center justify-center text-amber-400 shadow"><Bookmark size={14} /></div>
                        <span className="text-[9px] mt-0.5">1,210</span>
                      </div>
                    </div>
                  </div>
                )}

                {activePlatform === 'facebook' && (
                  <div className="bg-white dark:bg-stone-900 rounded-xl border border-stone-200 dark:border-stone-800 shadow-sm overflow-hidden flex flex-col">
                    {/* Header Pengirim */}
                    <div className="flex items-center gap-2.5 p-3">
                      <div className="w-8 h-8 rounded-full bg-emerald-600 flex items-center justify-center text-white font-extrabold text-xs">
                        SP
                      </div>
                      <div>
                        <div className="flex items-center gap-1">
                          <p className="text-xs font-bold text-stone-800 dark:text-stone-200 leading-none">SPPG Pangkalan Mansyur 3</p>
                          <span className="text-blue-500 text-[10px]">🌐</span>
                        </div>
                        <p className="text-[9px] text-stone-400 mt-0.5">Sponsor • Hari ini pukul 11:32</p>
                      </div>
                    </div>

                    {/* Konten Utama Teks */}
                    <div className="px-3 pb-2">
                      <div className="text-xs text-stone-800 dark:text-stone-200 whitespace-pre-wrap font-sans leading-relaxed max-h-[140px] overflow-y-auto bg-stone-50 dark:bg-stone-950 p-2.5 rounded-lg border border-stone-200/50 dark:border-stone-800/50">
                        {currentCaption}
                      </div>
                    </div>

                    {/* Visual Lampiran Facebook */}
                    <div className="bg-stone-50 dark:bg-stone-950 border-t border-b border-stone-100 dark:border-stone-800 p-2 flex justify-between items-center">
                      <div className="p-1 pl-2">
                        <p className="text-[9px] uppercase tracking-wider text-stone-400 font-bold">SPPG.KEMENKES.GO.ID</p>
                        <p className="text-xs font-bold text-stone-800 dark:text-stone-200">Program Penyaluran Gizi Emas Teratur</p>
                      </div>
                      <button className="bg-stone-200 dark:bg-stone-800 hover:bg-stone-300 text-stone-700 dark:text-stone-200 font-bold text-[10px] px-3 py-1.5 rounded-md transition-colors whitespace-nowrap">
                        Selengkapnya
                      </button>
                    </div>

                    {/* Bar Tombol Interaksi */}
                    <div className="grid grid-cols-3 gap-0.5 border-t border-stone-100 dark:border-stone-800 text-center py-1.5 text-[11px] text-stone-500 dark:text-stone-400 font-semibold">
                      <div className="hover:bg-stone-50 dark:hover:bg-stone-800 py-1 rounded cursor-pointer transition-colors flex items-center justify-center gap-1">
                        👍 <span>Suka</span>
                      </div>
                      <div className="hover:bg-stone-50 dark:hover:bg-stone-800 py-1 rounded cursor-pointer transition-colors flex items-center justify-center gap-1">
                        💬 <span>Komentar</span>
                      </div>
                      <div className="hover:bg-stone-50 dark:hover:bg-stone-800 py-1 rounded cursor-pointer transition-colors flex items-center justify-center gap-1">
                        ↗️ <span>Bagikan</span>
                      </div>
                    </div>
                  </div>
                )}

                {/* Karakter Limit Meter */}
                <div className="mt-3 flex justify-between items-center text-[10px] text-stone-400 dark:text-stone-500 font-semibold">
                  <span>Panjang Karakter: {currentCaption.length}</span>
                  <span>
                    Maks: {activePlatform === 'instagram' ? '2,200' : activePlatform === 'tiktok' ? '4,000' : '63,206'}
                  </span>
                </div>

              </div>
            </div>

            {/* Panel Riwayat Pembuatan */}
            <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 p-4 shadow-sm flex flex-col max-h-[180px]">
              <div className="flex justify-between items-center mb-2 pb-1.5 border-b border-stone-100 dark:border-stone-800">
                <div className="flex items-center gap-1.5">
                  <History size={16} className="text-emerald-600 dark:text-emerald-400" />
                  <h3 className="font-bold text-xs text-stone-800 dark:text-stone-100">Riwayat Cloud</h3>
                </div>
                {history.length > 0 && (
                  <button
                    onClick={clearAllHistory}
                    className="text-[9px] font-extrabold text-rose-500 hover:text-rose-600 transition-colors uppercase tracking-wider"
                  >
                    Hapus
                  </button>
                )}
              </div>

              <div className="flex-1 overflow-y-auto space-y-1.5 pr-1">
                {history.length === 0 ? (
                  <div className="flex flex-col items-center justify-center h-full text-stone-400 dark:text-stone-500 py-4 gap-0.5">
                    <History size={18} className="stroke-1" />
                    <p className="text-[10px]">Belum ada riwayat.</p>
                  </div>
                ) : (
                  history.map((entry) => (
                    <div
                      key={entry.id}
                      onClick={() => reloadFromHistory(entry)}
                      className="p-2 bg-stone-50/50 hover:bg-stone-100/50 dark:bg-stone-950/20 dark:hover:bg-stone-800/40 rounded-lg border border-stone-200/50 dark:border-stone-800/50 cursor-pointer transition-all flex justify-between items-center gap-2"
                      title="Klik untuk memuat ulang data"
                    >
                      <div className="flex-1 min-w-0">
                        <div className="flex items-center gap-1">
                          <span className="text-[9px] px-1 bg-stone-200 dark:bg-stone-800 rounded font-extrabold uppercase text-stone-600 dark:text-stone-400">
                            {entry.platform || 'ig'}
                          </span>
                          <p className="text-[10px] font-bold text-stone-700 dark:text-stone-300 truncate">
                            {entry.templateName}
                          </p>
                        </div>
                        <p className="text-[10px] text-stone-500 dark:text-stone-400 truncate mt-0.5">
                          "{entry.compiledText?.substring(0, 45)}..."
                        </p>
                      </div>
                      <button
                        onClick={(e) => deleteHistoryEntry(entry.id, e)}
                        className="p-1 text-stone-400 hover:text-rose-600 hover:bg-white dark:hover:bg-stone-800 rounded transition-colors"
                      >
                        <Trash2 size={11} />
                      </button>
                    </div>
                  ))
                )}
              </div>
            </div>

          </section>

          {}
          {/* KOLOM KANAN (HEALTH AUDITOR & AI ASSISTANT) */}
          <section className="lg:col-span-4 flex flex-col gap-6">
            
            {/* Tab Auditor & AI */}
            <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 p-4 shadow-sm flex flex-col flex-1">
              
              <div className="flex border-b border-stone-100 dark:border-stone-800 pb-2 mb-3">
                <button
                  onClick={() => setActiveAuditTab('audit')}
                  className={`flex-1 flex items-center justify-center gap-1.5 py-1.5 text-xs font-extrabold rounded-lg transition-colors ${
                    activeAuditTab === 'audit'
                      ? 'bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-400'
                      : 'text-stone-400 hover:text-stone-600 dark:hover:text-stone-200'
                  }`}
                >
                  <Sliders size={14} />
                  <span>Quality Audit</span>
                </button>
                <button
                  onClick={() => setActiveAuditTab('ai_optimize')}
                  className={`flex-1 flex items-center justify-center gap-1.5 py-1.5 text-xs font-extrabold rounded-lg transition-colors relative ${
                    activeAuditTab === 'ai_optimize'
                      ? 'bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-400'
                      : 'text-stone-400 hover:text-stone-600 dark:hover:text-stone-200'
                  }`}
                >
                  <Cpu size={14} />
                  <span>AI Smart Optimizer</span>
                  <span className="absolute -top-1 -right-1 flex h-2 w-2">
                    <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                    <span className="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
                  </span>
                </button>
              </div>

              {/* AUDIT VIEW PANEL */}
              {activeAuditTab === 'audit' && (
                <div className="flex-1 flex flex-col">
                  
                  {/* Gauge Nilai Kesehatan Caption */}
                  <div className="bg-gradient-to-r from-emerald-600 to-teal-600 text-white rounded-xl p-4 text-center shadow-sm mb-4">
                    <p className="text-[10px] font-bold uppercase tracking-widest text-emerald-100">Kesehatan Formula Caption</p>
                    <div className="my-2 flex items-baseline justify-center gap-0.5">
                      <span className="text-4xl font-black">{auditResult.score}</span>
                      <span className="text-sm font-semibold text-emerald-100">/100</span>
                    </div>
                    <div className="w-full bg-emerald-800/60 rounded-full h-2 mt-2">
                      <div 
                        className="bg-white h-2 rounded-full transition-all duration-500" 
                        style={{ width: `${auditResult.score}%` }}
                      ></div>
                    </div>
                    <p className="text-[10px] text-emerald-100/90 mt-2 italic">
                      {auditResult.score === 100 
                        ? "Luar biasa! Caption Anda sudah memenuhi semua standar formula interaksi terbaik!" 
                        : auditResult.score >= 70 
                        ? "Caption sudah sangat bagus. Tingkatkan sedikit lagi untuk hasil sempurna!" 
                        : "Gunakan panduan audit di bawah atau gunakan AI untuk memoles secara instan!"}
                    </p>
                  </div>

                  {/* Checklist Detail */}
                  <div className="flex-1 overflow-y-auto space-y-3 pr-1 max-h-[380px]">
                    {auditResult.items.map((item) => (
                      <div 
                        key={item.id} 
                        className={`p-3 rounded-xl border text-xs transition-colors flex gap-2.5 items-start ${
                          item.passed 
                            ? 'bg-emerald-50/30 border-emerald-100 dark:bg-emerald-950/10 dark:border-emerald-900/40' 
                            : 'bg-stone-50 border-stone-200 dark:bg-stone-900/40 dark:border-stone-800'
                        }`}
                      >
                        <div className="mt-0.5 flex-shrink-0">
                          {item.passed ? (
                            <CheckCircle2 size={15} className="text-emerald-600 dark:text-emerald-400" />
                          ) : (
                            <HelpCircle size={15} className="text-stone-400 dark:text-stone-500" />
                          )}
                        </div>
                        <div>
                          <p className={`font-bold ${item.passed ? 'text-emerald-800 dark:text-emerald-300' : 'text-stone-600 dark:text-stone-400'}`}>
                            {item.label}
                          </p>
                          <p className="text-[10px] text-stone-500 dark:text-stone-400 leading-normal mt-0.5">
                            {item.desc}
                          </p>
                        </div>
                      </div>
                    ))}
                  </div>

                </div>
              )}

              {/* AI OPTIMIZER PANEL */}
              {activeAuditTab === 'ai_optimize' && (
                <div className="flex-1 flex flex-col justify-between">
                  
                  <div className="space-y-4">
                    <div className="bg-amber-50 dark:bg-amber-950/20 border border-amber-100 dark:border-amber-900/40 p-3 rounded-xl text-[11px] text-amber-800 dark:text-amber-300 leading-relaxed">
                      💡 **Cara Kerja:** AI akan memeriksa draf caption Anda saat ini, menyusunnya kembali agar pas dengan pola **Formula Sempurna (Hook → Value → CTA → Hashtag)** dan mengoptimalkannya sesuai gaya bahasa pilihan Anda!
                    </div>

                    <div className="flex flex-col gap-1.5">
                      <label className="text-[10px] font-bold uppercase tracking-wider text-stone-500 dark:text-stone-400 flex items-center gap-1">
                        <CornerDownRight size={10} /> Sesuaikan Karakter Gaya AI (Opsional)
                      </label>
                      <textarea
                        rows={4}
                        value={aiCustomPrompt}
                        onChange={(e) => setAiCustomPrompt(e.target.value)}
                        placeholder="Contoh: Buat nadanya lebih antusias, tambahkan fakta kesehatan baru tentang pencegahan stunting, atau buat CTA-nya mengajak save postingan."
                        className="text-xs p-2.5 bg-stone-50 dark:bg-stone-950 border border-stone-200 dark:border-stone-800 rounded-xl focus:outline-none focus:ring-1 focus:ring-emerald-500 resize-none font-sans"
                      />
                    </div>
                  </div>

                  <div className="pt-4 border-t border-stone-100 dark:border-stone-800 mt-4">
                    <button
                      type="button"
                      disabled={isAiLoading || !currentCaption}
                      onClick={handleAiOptimize}
                      className="w-full flex items-center justify-center gap-2 py-2.5 bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 disabled:from-stone-300 disabled:to-stone-400 dark:disabled:from-stone-800 dark:disabled:to-stone-900 text-white font-bold text-xs rounded-xl shadow transition-all duration-150"
                    >
                      {isAiLoading ? (
                        <>
                          <div className="w-3.5 h-3.5 border-2 border-white border-t-transparent rounded-full animate-spin"></div>
                          <span>AI Sedang Meramu Caption...</span>
                        </>
                      ) : (
                        <>
                          <Sparkles size={14} className="animate-pulse" />
                          <span>Mulai Optimasi AI Sekarang</span>
                        </>
                      )}
                    </button>
                    {!currentCaption && (
                      <p className="text-[9px] text-center text-rose-500 mt-1.5 font-semibold">
                        * Isi draf caption atau klik 'Gunakan Data Uji' terlebih dahulu.
                      </p>
                    )}
                  </div>

                </div>
              )}

            </div>

          </section>

        </main>
      )}

      {/* MODAL: TAMBAH / EDIT TEMPLATE */}
      {isTemplateModalOpen && (
        <div className="fixed inset-0 bg-black/50 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 max-w-md w-full shadow-2xl p-6">
            <div className="flex justify-between items-center mb-4">
              <h3 className="font-bold text-lg text-stone-900 dark:text-stone-100">
                {editingTemplate ? 'Edit Template' : 'Buat Template Baru'}
              </h3>
              <button 
                onClick={() => setIsTemplateModalOpen(false)}
                className="p-1 hover:bg-stone-100 dark:hover:bg-stone-800 rounded-full text-stone-400"
              >
                <X size={18} />
              </button>
            </div>

            <form onSubmit={handleSaveTemplate} className="space-y-4">
              <div className="flex flex-col gap-1">
                <label className="text-xs font-bold uppercase tracking-wide text-stone-500 dark:text-stone-400">Nama Template</label>
                <input
                  type="text"
                  required
                  value={newTemplateName}
                  onChange={(e) => setNewTemplateName(e.target.value)}
                  placeholder="Contoh: 🥦 Kampanye Makan Bergizi"
                  className="text-sm px-3.5 py-2 bg-stone-50 dark:bg-stone-950 border border-stone-200 dark:border-stone-800 rounded-xl focus:outline-none focus:ring-1 focus:ring-emerald-500"
                />
              </div>

              <div className="flex flex-col gap-1">
                <label className="text-xs font-bold uppercase tracking-wide text-stone-500 dark:text-stone-400">Konten Template</label>
                <textarea
                  rows={8}
                  required
                  value={newTemplateContent}
                  onChange={(e) => setNewTemplateContent(e.target.value)}
                  placeholder={`Gunakan penanda {{placeholder}} untuk membuat field isian dinamis secara otomatis.\n\nContoh:\n🍽️ MENU HARI INI | {{tanggal}}\nLokasi: {{lokasi}}\n\nMenu:\n{{menu}}\n\n{{hashtag}}`}
                  className="text-sm px-3.5 py-2 bg-stone-50 dark:bg-stone-950 border border-stone-200 dark:border-stone-800 rounded-xl focus:outline-none focus:ring-1 focus:ring-emerald-500 resize-none font-mono text-xs leading-relaxed"
                />
                <p className="text-[10px] text-stone-400 dark:text-stone-500">
                  💡 Gunakan <code className="text-emerald-600 dark:text-emerald-400 font-bold">{"{{menu}}"}</code> untuk meluncurkan form array otomatis dan <code className="text-emerald-600 dark:text-emerald-400 font-bold">{"{{hashtag}}"}</code> untuk pemilih hashtag global.
                </p>
              </div>

              <div className="flex justify-end gap-2 pt-2">
                <button
                  type="button"
                  onClick={() => setIsTemplateModalOpen(false)}
                  className="px-4 py-2 bg-stone-100 hover:bg-stone-200 dark:bg-stone-800 dark:hover:bg-stone-700 text-stone-700 dark:text-stone-300 text-xs font-bold rounded-lg transition-colors"
                >
                  Batal
                </button>
                <button
                  type="submit"
                  className="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg transition-colors"
                >
                  Simpan Template
                </button>
              </div>
            </form>
          </div>
        </div>
      )}

      {/* MODAL: PUSTAKA HASHTAG GLOBAL */}
      {isHashtagModalOpen && (
        <div className="fixed inset-0 bg-black/50 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white dark:bg-stone-900 rounded-2xl border border-stone-200 dark:border-stone-800 max-w-md w-full shadow-2xl p-6">
            <div className="flex justify-between items-center mb-4">
              <h3 className="font-bold text-lg text-stone-900 dark:text-stone-100 flex items-center gap-1.5">
                <Tag size={18} className="text-emerald-600" /> Kelola Pustaka Hashtag
              </h3>
              <button 
                onClick={() => setIsHashtagModalOpen(false)}
                className="p-1 hover:bg-stone-100 dark:hover:bg-stone-800 rounded-full text-stone-400"
              >
                <X size={18} />
              </button>
            </div>

            {/* Tambah Hashtag */}
            <form onSubmit={handleAddHashtag} className="flex gap-2 mb-4">
              <input
                type="text"
                required
                value={newHashtagInput}
                onChange={(e) => setNewHashtagInput(e.target.value)}
                placeholder="Contoh: #HidupSehat"
                className="flex-1 text-sm px-3.5 py-1.5 bg-stone-50 dark:bg-stone-950 border border-stone-200 dark:border-stone-800 rounded-lg focus:outline-none focus:ring-1 focus:ring-emerald-500"
              />
              <button
                type="submit"
                className="px-3.5 py-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-lg transition-colors"
              >
                Tambah
              </button>
            </form>

            <p className="text-[11px] font-bold text-stone-400 dark:text-stone-500 uppercase tracking-wider mb-2">Daftar Hashtag Aktif</p>
            
            {/* Grid List Hashtag Global */}
            <div className="space-y-1.5 max-h-[220px] overflow-y-auto pr-1">
              {hashtags.map((tag) => (
                <div 
                  key={tag} 
                  className="flex justify-between items-center py-1.5 px-3 bg-stone-50 dark:bg-stone-950 rounded-lg border border-stone-100 dark:border-stone-900"
                >
                  <span className="text-sm font-semibold text-emerald-600 dark:text-emerald-400">{tag}</span>
                  <button
                    type="button"
                    onClick={() => handleDeleteHashtag(tag)}
                    className="p-1 hover:text-rose-500 text-stone-400 hover:bg-stone-100 dark:hover:bg-stone-800 rounded transition-colors"
                    title="Hapus hashtag dari koleksi"
                  >
                    <Trash2 size={13} />
                  </button>
                </div>
              ))}
            </div>

            <div className="flex justify-end pt-4 mt-2 border-t border-stone-100 dark:border-stone-800">
              <button
                onClick={() => setIsHashtagModalOpen(false)}
                className="px-4 py-2 bg-stone-100 dark:bg-stone-800 text-stone-700 dark:text-stone-300 text-xs font-bold rounded-lg"
              >
                Selesai
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Footer Hak Cipta */}
      <footer className="py-4 border-t border-stone-200 dark:border-stone-800 bg-white dark:bg-stone-900 text-center text-xs text-stone-400 mt-auto">
        <p>&copy; 2026 SosmedCaption Pro - Dibuat untuk Indonesia Sehat & Bergizi.</p>
      </footer>

    </div>
  );
}