import React, { useState, useEffect, useRef, useMemo } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  MessageCircle, 
  BarChart3, 
  Settings, 
  Send, 
  Flame, 
  Coins, 
  Sparkles, 
  Smile, 
  Heart, 
  Coffee,
  Wallet,
  CheckCircle2,
  Calendar as CalendarIcon,
  ChevronRight,
  Target,
  Brain // 追加
} from 'lucide-react';

// --- キャラクター設定 ---
const CHARACTERS = {
  yui: { 
    id: 'yui',
    name: '結衣お姉さん', 
    description: 'しっかり者だけど、たまに甘やかしてくれる。',
    // 確実に表示される、日本人らしい可愛い女性の画像（Unsplash）に変更
    iconUrl: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?q=80&w=600&auto=format&fit=crop',
    fallbackUrl: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?q=80&w=600&auto=format&fit=crop',
    textColor: 'text-rose-600', 
    bgColor: 'bg-rose-100', 
    primaryColor: 'bg-rose-500',
    themeColor: 'rose',
    greeting: 'お疲れ様！今日もお仕事がんばったね。\n使ったお金、お姉さんに教えてくれる？',
    praise: ['えらいえらい！ちゃんと管理できてて偉いね。', 'すごいじゃない！お姉さん感心しちゃった。', 'その調子！一緒に目標まで頑張ろうね。', 'よしよし、よくできました♪'],
    prompt: 'ん？ごめんね、いくら使ったか分からなかった。\n数字で教えてもらえるかな？'
  },
  ryoko: {
    id: 'ryoko',
    name: '涼子お姉さん',
    description: 'クールで理知的。的確にアドバイスをくれる。',
    // 涼子お姉さんも合わせて変更（少しクールな印象）
    iconUrl: 'https://images.unsplash.com/photo-1544005313-94ddf0286df2?q=80&w=400&auto=format&fit=crop',
    fallbackUrl: 'https://images.unsplash.com/photo-1544005313-94ddf0286df2?q=80&w=400&auto=format&fit=crop',
    textColor: 'text-indigo-600',
    bgColor: 'bg-indigo-100',
    primaryColor: 'bg-indigo-500',
    themeColor: 'indigo',
    greeting: '今日も一日お疲れ様。\nさあ、今日の支出を記録してちょうだい。',
    praise: ['悪くないわね。計画通りじゃない。', 'よくやったわ。その調子で続けて。', 'ふふっ、やればできるじゃない。'],
    prompt: '金額が読み取れなかったわ。\n正確な数字を入力してくれる？'
  },
  mimi: {
    id: 'mimi',
    name: '美海お姉さん',
    description: 'とにかく甘やかしてくれる、優しいお姉さん。',
    // 美海お姉さんも合わせて変更（少し元気な印象）
    iconUrl: 'https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?q=80&w=400&auto=format&fit=crop',
    fallbackUrl: 'https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?q=80&w=400&auto=format&fit=crop',
    textColor: 'text-fuchsia-600',
    bgColor: 'bg-fuchsia-100',
    primaryColor: 'bg-fuchsia-500',
    themeColor: 'fuchsia',
    greeting: 'やっほー！今日もお疲れさまぁ〜✨\n今日いくら使ったか、教えて〜？',
    praise: ['天才じゃん！超えらい！', 'がんばったね〜よしよしっ！', '最高〜！その調子でいこっ！'],
    prompt: 'えーっと、数字が入ってないみたい！\nいくらだったか数字で教えて〜？'
  }
};

type CharacterType = keyof typeof CHARACTERS;

// --- メインコンポーネント ---
export default function App() {
  // --- State Management ---
  const [activeTab, setActiveTab] = useState<'home' | 'report' | 'settings'>('home');
  const [character, setCharacter] = useState<CharacterType>('yui');
  const [dailyBudget, setDailyBudget] = useState<number>(2000);
  const [inputText, setInputText] = useState('');
  
  // モックデータ: ゲーミフィケーション要素
  const [streak, setStreak] = useState(15);
  const [virtualSavings, setVirtualSavings] = useState(3500);
  const [savingGoalName, setSavingGoalName] = useState('温泉旅行');
  const [savingGoalAmount, setSavingGoalAmount] = useState(30000);
  
  // カスタムアバター画像を保持するStateを追加
  const [customAvatars, setCustomAvatars] = useState<Record<string, string>>({});
  
  // カスタム性格（プロンプト）を保持するStateを追加
  const [customPersonas, setCustomPersonas] = useState<Record<string, string>>({});
  
  // モックデータ: 家計簿トランザクション
  const [transactions, setTransactions] = useState<any[]>(() => {
    // 今月のダミーデータを生成
    const txs = [];
    const d = new Date();
    for(let i=1; i<d.getDate(); i++) {
      const dateStr = `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(i).padStart(2,'0')}`;
      txs.push({
        id: `mock-${i}`,
        date: dateStr,
        amount: Math.floor(Math.random() * 1500) + 300,
        category: '食費',
        type: 'expense'
      });
    }
    return txs;
  });

  // アバター会話用のState
  const [currentBotMessage, setCurrentBotMessage] = useState<string>(CHARACTERS['yui'].greeting);
  const [isThinking, setIsThinking] = useState(false);

  const activeChar = CHARACTERS[character];
  const todayStr = new Date().toISOString().split('T')[0];

  // --- 計算ロジック ---
  const todaysTotal = useMemo(() => {
    return transactions
      .filter(t => t.date === todayStr && t.type === 'expense')
      .reduce((sum, t) => sum + t.amount, 0);
  }, [transactions, todayStr]);

  const remainingBudget = dailyBudget - todaysTotal;
  const budgetProgress = Math.min((todaysTotal / dailyBudget) * 100, 100);

  // --- 副作用 ---
  // キャラ変更時に挨拶メッセージを更新
  useEffect(() => {
    setCurrentBotMessage(`（担当を${activeChar.name}に変更しました！）\n${activeChar.greeting}`);
  }, [character, activeChar.name, activeChar.greeting]);

  // --- ハンドラー ---
  const handleSendMessage = (e?: React.FormEvent) => {
    e?.preventDefault();
    if (!inputText.trim()) return;

    // 入力内容を保持してフォームをクリア
    const userInput = inputText;
    setInputText('');
    setIsThinking(true);

    // ダミーのAI判定処理（0.8秒後に返信）
    setTimeout(() => {
      // 全角数字を半角に変換し、カンマを除去して数字を抽出
      const normalizedText = userInput.replace(/[０-９]/g, (s) => String.fromCharCode(s.charCodeAt(0) - 0xFEE0)).replace(/,/g, '');
      const amountMatch = normalizedText.match(/\d+/);
      
      let botReply = '';
      
      if (amountMatch) {
        const amount = parseInt(amountMatch[0], 10);
        
        // 入力内容から金額と単位（円・えん）を取り除いて「品名・用途」を抽出
        const itemNameRaw = normalizedText.replace(amountMatch[0], '').replace(/(円|えん)/g, '').trim();
        // 品名が空（数字だけ入力された）場合は「お買い物」とする
        const itemName = itemNameRaw.length > 0 ? itemNameRaw : 'お買い物';
        
        // 簡易カテゴリ判定（キーワードを大幅に追加）
        let category = 'その他';
        const foodKeywords = ['コンビニ', '弁当', 'コーヒー', 'スーパー', 'ランチ', 'ご飯', 'ごはん', 'カフェ', '飲み会', 'マック', 'スタバ', '水', 'お茶', 'お菓子'];
        const transportKeywords = ['電車', 'タクシー', 'バス', '交通費', 'suica', 'pasmo', '切符', '新幹線', 'チャージ'];
        const entKeywords = ['本', '映画', 'ゲーム', '漫画', 'サブスク', 'ライブ', 'カラオケ'];
        const dailyKeywords = ['薬局', 'ドラッグストア', '日用品', 'ティッシュ', '洗剤', 'シャンプー', '百均', 'ダイソー'];
        const fashionKeywords = ['服', '靴', '美容室', 'コスメ', '化粧品'];

        if (foodKeywords.some(kw => itemName.toLowerCase().includes(kw))) category = '食費';
        else if (transportKeywords.some(kw => itemName.toLowerCase().includes(kw))) category = '交通費';
        else if (entKeywords.some(kw => itemName.toLowerCase().includes(kw))) category = 'エンタメ';
        else if (dailyKeywords.some(kw => itemName.toLowerCase().includes(kw))) category = '日用品';
        else if (fashionKeywords.some(kw => itemName.toLowerCase().includes(kw))) category = '美容・衣服';

        // トランザクションを追加
        const newTx = {
          id: `tx-${Date.now()}`,
          date: todayStr,
          amount,
          category,
          itemName, // 抽出した品名を保存
          type: 'expense',
          memo: userInput
        };
        setTransactions(prev => [...prev, newTx]);

        // キャラに応じたランダムな褒め言葉
        const praise = activeChar.praise[Math.floor(Math.random() * activeChar.praise.length)];
        
        // 返信メッセージに「品名」を組み込む
        if (character === 'yui') botReply = `${itemName}で${amount}円ね。「${category}」として記録しておいたよ！\n${praise}`;
        if (character === 'ryoko') botReply = `${itemName}で${amount}円。「${category}」で記録したわ。\n${praise}`;
        if (character === 'mimi') botReply = `${itemName}で${amount}円だね！「${category}」で記録したよ✨\n${praise}`;
        
        // --- カスタム性格設定の反映（プロトタイプ用の擬似表現） ---
        const persona = customPersonas[character];
        if (persona && persona.trim()) {
          botReply = `（※「${persona}」を意識して返信しています！）\n` + botReply;
        }
        
      } else {
        botReply = activeChar.prompt;
      }

      setCurrentBotMessage(botReply);
      setIsThinking(false);
    }, 800);
  };

  // --- UI コンポーネント ---
  const renderHome = () => (
    <motion.div 
      key="home"
      initial={{ opacity: 0, x: -20 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: 20 }}
      className="flex flex-col h-full bg-slate-50 relative"
    >
      {/* Top Header Section (Goal & Budget) */}
      <div className="bg-white px-4 py-3 shadow-sm z-10 sticky top-0">
        {/* Goal Info */}
        <div className="flex justify-between items-center mb-3 pb-2.5 border-b border-gray-100 border-dashed">
          <div className="flex items-center gap-1.5 text-xs text-gray-600 font-medium">
            <Target size={14} className={activeChar.textColor} />
            目的: {savingGoalName}
          </div>
          <div className="text-xs text-gray-500">
            あと <span className={`font-bold ${activeChar.textColor}`}>¥{Math.max(0, savingGoalAmount - virtualSavings).toLocaleString()}</span>
          </div>
        </div>

        {/* Budget Gauge */}
        <div className="flex justify-between items-end mb-2">
          <span className="text-sm font-medium text-gray-500">今日の予算</span>
          <span className="text-sm font-bold">
            残り <span className={remainingBudget < 0 ? 'text-red-500' : 'text-gray-900'}>¥{remainingBudget.toLocaleString()}</span> / ¥{dailyBudget.toLocaleString()}
          </span>
        </div>
        <div className="h-3 w-full bg-gray-100 rounded-full overflow-hidden">
          <motion.div 
            initial={{ width: 0 }}
            animate={{ width: `${budgetProgress}%` }}
            transition={{ duration: 0.5, ease: "easeOut" }}
            className={`h-full ${remainingBudget < 0 ? 'bg-red-500' : activeChar.primaryColor}`}
          />
        </div>
        {remainingBudget < 0 && (
          <p className="text-xs text-red-500 mt-1 text-right">予算をオーバーしています！</p>
        )}
      </div>

      {/* Avatar & Conversation Area */}
      <div className="flex-1 overflow-hidden flex flex-col items-center justify-end relative">
        
        {/* 背景画像として画面全体にキャラクターを表示（アニメーションなし） */}
        <motion.img 
          key={character}
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ duration: 0.3 }}
          // アップロードされた画像があればそれを優先、なければデフォルト画像
          src={customAvatars[character] || activeChar.iconUrl} 
          alt={activeChar.name} 
          className="absolute inset-0 w-full h-full object-cover object-top"
        />

        {/* 画面下部のグラデーション（吹き出しを見やすくするため） */}
        <div className="absolute inset-x-0 bottom-0 h-1/2 bg-gradient-to-t from-black/30 to-transparent z-0" />

        <div className="w-full max-w-sm flex flex-col items-center justify-end h-full relative z-10 pb-4 px-4">
          
          {/* Name Tag */}
          <div className={`mb-3 px-6 py-1.5 rounded-full bg-white/90 backdrop-blur-sm shadow-md text-xs font-bold border border-white/50 ${activeChar.textColor} z-20`}>
            {activeChar.name}
          </div>

          {/* Speech Bubble (アバターの下に配置) */}
          <div className="w-full min-h-[100px]">
            <AnimatePresence mode="wait">
              <motion.div
                key={isThinking ? 'thinking' : currentBotMessage}
                initial={{ opacity: 0, y: -10, scale: 0.95 }}
                animate={{ opacity: 1, y: 0, scale: 1 }}
                exit={{ opacity: 0, scale: 0.95 }}
                transition={{ duration: 0.2 }}
                className="relative bg-white px-6 py-5 rounded-[2rem] shadow-sm border border-gray-100 w-full text-center mt-2"
              >
                {/* しっぽ（上向きに変更） */}
                <div className="absolute -top-3 left-1/2 -translate-x-1/2 w-6 h-6 bg-white border-t border-l border-gray-100 transform rotate-45 rounded-sm"></div>

                {isThinking ? (
                  <div className="flex items-center justify-center gap-1.5 h-6">
                    <motion.div animate={{ y: [0, -6, 0] }} transition={{ repeat: Infinity, duration: 0.6 }} className={`w-2.5 h-2.5 rounded-full ${activeChar.bgColor}`} />
                    <motion.div animate={{ y: [0, -6, 0] }} transition={{ repeat: Infinity, duration: 0.6, delay: 0.2 }} className={`w-2.5 h-2.5 rounded-full ${activeChar.primaryColor}`} />
                    <motion.div animate={{ y: [0, -6, 0] }} transition={{ repeat: Infinity, duration: 0.6, delay: 0.4 }} className={`w-2.5 h-2.5 rounded-full ${activeChar.textColor}`} />
                  </div>
                ) : (
                  <div className="whitespace-pre-wrap text-gray-800 font-bold text-sm leading-relaxed">
                    {currentBotMessage}
                  </div>
                )}
              </motion.div>
            </AnimatePresence>
          </div>
        </div>
      </div>

      {/* Input Area */}
      <div className="bg-white p-3 border-t border-gray-100 sticky bottom-0 z-20">
        <form onSubmit={handleSendMessage} className="flex gap-2">
          <input
            type="text"
            value={inputText}
            onChange={(e) => setInputText(e.target.value)}
            placeholder="例: コンビニ 弁当 500"
            className="flex-1 bg-gray-100 rounded-full px-4 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-opacity-50 transition-shadow"
            style={{ '--tw-ring-color': 'var(--active-color)' } as any}
          />
          <button 
            type="submit"
            disabled={!inputText.trim()}
            className={`p-3 rounded-full text-white transition-colors disabled:opacity-50 disabled:cursor-not-allowed ${activeChar.primaryColor}`}
          >
            <Send size={18} />
          </button>
        </form>
      </div>
    </motion.div>
  );

  const renderReport = () => {
    // 簡易カレンダー生成ロジック
    const now = new Date();
    const daysInMonth = new Date(now.getFullYear(), now.getMonth() + 1, 0).getDate();
    const calendarDays = Array.from({ length: daysInMonth }, (_, i) => i + 1);
    
    // 今月の総支出
    const monthlyTotal = transactions.reduce((sum, t) => sum + t.amount, 0);

    return (
      <motion.div 
        key="report"
        initial={{ opacity: 0, x: 20 }}
        animate={{ opacity: 1, x: 0 }}
        exit={{ opacity: 0, x: -20 }}
        className="flex flex-col h-full bg-gray-50 overflow-y-auto"
      >
        <div className="p-5">
          {/* Character Banner */}
          <div className={`${activeChar.bgColor} rounded-2xl p-4 flex items-center gap-4 mb-6 shadow-sm border border-white/50`}>
            <div className={`w-12 h-12 rounded-full flex items-center justify-center bg-white shadow-sm overflow-hidden ${activeChar.textColor}`}>
              <img 
                // カスタム画像を優先
                src={customAvatars[character] || activeChar.iconUrl} 
                alt={activeChar.name} 
                className="w-full h-full object-cover" 
              />
            </div>
            <div>
              <h3 className={`font-bold text-sm ${activeChar.textColor}`}>今月もお疲れ様！</h3>
              <p className="text-xs text-gray-600 mt-1">毎日コツコツ入力できていて偉いね！<br/>一緒に目標クリアを目指そうね。</p>
            </div>
          </div>

          {/* Monthly Summary */}
          <div className="bg-white rounded-2xl p-5 shadow-sm mb-6 border border-gray-100">
            <h2 className="text-gray-500 text-sm font-medium mb-1 flex items-center gap-2">
              <CalendarIcon size={16} />
              {now.getMonth() + 1}月の総支出
            </h2>
            <div className="text-3xl font-black text-gray-900">
              ¥{monthlyTotal.toLocaleString()}
            </div>
          </div>

          {/* Savings Goal Progress */}
          <div className="bg-white rounded-2xl p-5 shadow-sm mb-6 border border-gray-100">
            <h3 className="text-sm font-bold text-gray-800 mb-4 flex items-center gap-2">
              <Target size={18} className={activeChar.textColor} />
              目標: {savingGoalName}
            </h3>
            
            <div className="flex justify-between items-end mb-2">
              <span className="text-xs font-medium text-gray-500">達成率 {Math.floor((virtualSavings / savingGoalAmount) * 100)}%</span>
              <span className="text-sm font-bold text-gray-900">
                ¥{virtualSavings.toLocaleString()} <span className="text-xs text-gray-400 font-normal">/ ¥{savingGoalAmount.toLocaleString()}</span>
              </span>
            </div>
            
            <div className="h-4 w-full bg-gray-100 rounded-full overflow-hidden relative">
              <motion.div 
                initial={{ width: 0 }}
                animate={{ width: `${Math.min((virtualSavings / savingGoalAmount) * 100, 100)}%` }}
                transition={{ duration: 1, ease: "easeOut" }}
                className={`h-full ${activeChar.primaryColor} opacity-80`}
              />
            </div>
            <p className="text-xs text-gray-500 mt-3 text-center bg-gray-50 py-2 rounded-lg">
              目標達成まで、あと <span className={`font-bold ${activeChar.textColor}`}>¥{Math.max(0, savingGoalAmount - virtualSavings).toLocaleString()}</span> !
            </p>
          </div>

          {/* Mini Calendar */}
          <div className="bg-white rounded-2xl p-5 shadow-sm border border-gray-100">
            <h3 className="text-sm font-bold text-gray-800 mb-4 flex items-center gap-2">
              <Sparkles size={16} className={activeChar.textColor} />
              今月の記録カレンダー
            </h3>
            <div className="grid grid-cols-7 gap-2">
              {['日', '月', '火', '水', '木', '金', '土'].map(d => (
                <div key={d} className="text-center text-[10px] text-gray-400 font-medium mb-1">{d}</div>
              ))}
              {/* 月初めの空白（プロトタイプなので簡易的に1日スタートと仮定） */}
              {Array.from({length: new Date(now.getFullYear(), now.getMonth(), 1).getDay()}).map((_, i) => (
                <div key={`empty-${i}`} />
              ))}
              
              {calendarDays.map(day => {
                const dateStr = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}-${String(day).padStart(2,'0')}`;
                const hasTx = transactions.some(t => t.date === dateStr);
                const isToday = day === now.getDate();
                
                return (
                  <div 
                    key={day} 
                    className={`aspect-square rounded-full flex flex-col items-center justify-center text-xs relative
                      ${isToday ? 'bg-gray-900 text-white font-bold' : 'text-gray-600'}
                    `}
                  >
                    {day}
                    {hasTx && (
                      <motion.div 
                        initial={{ scale: 0 }}
                        animate={{ scale: 1 }}
                        className={`absolute -bottom-1 w-1.5 h-1.5 rounded-full ${activeChar.primaryColor}`} 
                      />
                    )}
                  </div>
                );
              })}
            </div>
            <div className="mt-4 flex items-center justify-center gap-2 text-xs text-gray-500 bg-gray-50 py-2 rounded-lg">
              <div className={`w-2 h-2 rounded-full ${activeChar.primaryColor}`} />
              <span>記録した日（ストリーク継続中！）</span>
            </div>
          </div>
        </div>
      </motion.div>
    );
  };

  const renderSettings = () => (
    <motion.div 
      key="settings"
      initial={{ opacity: 0, x: 20 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: -20 }}
      className="flex flex-col h-full bg-gray-50 overflow-y-auto"
    >
      <div className="p-5 space-y-6">
        <h2 className="text-lg font-bold text-gray-900 mb-2">アプリ設定</h2>

        {/* 貯金目標の設定 */}
        <div className="bg-white rounded-2xl p-5 shadow-sm border border-gray-100">
          <label className="flex items-center gap-2 text-sm font-bold text-gray-800 mb-4">
            <Target size={18} className={activeChar.textColor} />
            貯金の目的を設定
          </label>
          <div className="space-y-4">
            <div>
              <span className="text-xs text-gray-500 font-medium ml-1">目的 (何のために貯める？)</span>
              <input 
                type="text" 
                value={savingGoalName}
                onChange={(e) => setSavingGoalName(e.target.value)}
                placeholder="例: ハワイ旅行、新しいPC"
                className="w-full mt-1 bg-gray-50 rounded-xl py-3 px-4 text-sm font-bold text-gray-900 focus:outline-none focus:ring-2 focus:ring-opacity-50 transition-shadow"
                style={{ '--tw-ring-color': 'var(--active-color)' } as any}
              />
            </div>
            <div>
              <span className="text-xs text-gray-500 font-medium ml-1">目標金額</span>
              <div className="relative mt-1">
                <span className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-500 font-medium">¥</span>
                <input 
                  type="number" 
                  value={savingGoalAmount}
                  onChange={(e) => setSavingGoalAmount(Number(e.target.value) || 0)}
                  className="w-full bg-gray-50 rounded-xl py-3 pl-8 pr-4 text-sm font-bold text-gray-900 focus:outline-none focus:ring-2 focus:ring-opacity-50 transition-shadow"
                  style={{ '--tw-ring-color': 'var(--active-color)' } as any}
                />
              </div>
            </div>
          </div>
        </div>

        {/* 予算設定 */}
        <div className="bg-white rounded-2xl p-5 shadow-sm border border-gray-100">
          <label className="flex items-center gap-2 text-sm font-bold text-gray-800 mb-4">
            <Wallet size={18} className={activeChar.textColor} />
            1日の予算を設定
          </label>
          <div className="relative">
            <span className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-500 font-medium">¥</span>
            <input 
              type="number" 
              value={dailyBudget}
              onChange={(e) => setDailyBudget(Number(e.target.value) || 0)}
              className="w-full bg-gray-50 rounded-xl py-3 pl-8 pr-4 text-lg font-bold text-gray-900 focus:outline-none focus:ring-2 focus:ring-opacity-50 transition-shadow"
              style={{ '--tw-ring-color': 'var(--active-color)' } as any}
            />
          </div>
          <p className="text-xs text-gray-500 mt-3 leading-relaxed">
            この予算を下回ると、差額が「仮想貯金」として貯まっていきます！無理のない金額を設定しましょう。
          </p>
        </div>

        {/* キャラクター選択 */}
        <div className="bg-white rounded-2xl p-5 shadow-sm border border-gray-100">
          <h3 className="text-sm font-bold text-gray-800 mb-4 flex items-center gap-2">
            <Smile size={18} className={activeChar.textColor} />
            パートナーを選ぶ
          </h3>
          <div className="space-y-3">
            {(Object.keys(CHARACTERS) as CharacterType[]).map((charKey) => {
              const char = CHARACTERS[charKey];
              const isSelected = character === charKey;
              return (
                <div key={charKey} className={`rounded-xl border-2 transition-all relative overflow-hidden ${isSelected ? `border-${char.themeColor}-400 bg-${char.themeColor}-50` : 'border-transparent bg-gray-50 hover:bg-gray-100'}`} style={{ borderColor: isSelected ? 'currentColor' : 'transparent' }}>
                  <button
                    onClick={() => setCharacter(charKey)}
                    className="w-full flex items-center gap-4 p-3 text-left"
                    style={{ color: isSelected ? 'var(--active-color)' : 'inherit' }}
                  >
                    <div className={`w-12 h-12 rounded-full flex items-center justify-center flex-shrink-0 bg-white shadow-sm overflow-hidden ${char.textColor}`}>
                      <img 
                        // カスタム画像を優先
                        src={customAvatars[charKey] || char.iconUrl} 
                        alt={char.name} 
                        className="w-full h-full object-cover" 
                      />
                    </div>
                    <div className="flex-1">
                      <div className="font-bold text-sm text-gray-900 flex items-center gap-2">
                        {char.name}
                        {isSelected && <CheckCircle2 size={14} className={char.textColor} />}
                      </div>
                      <div className="text-xs text-gray-500 mt-0.5">{char.description}</div>
                    </div>
                  </button>
                  
                  {/* 選択中のキャラクターの下に詳細設定を表示 */}
                  {isSelected && (
                    <div className="px-4 pb-4 pt-2 border-t border-gray-100 bg-white/50 space-y-4">
                      {/* 性格チューニング */}
                      <div>
                        <label className={`text-[10px] font-bold text-gray-700 mb-1.5 flex items-center gap-1`}>
                          <Brain size={12} className={char.textColor} />
                          性格をチューニング (AIへの指示)
                        </label>
                        <textarea
                          value={customPersonas[charKey] || ''}
                          onChange={(e) => setCustomPersonas(prev => ({ ...prev, [charKey]: e.target.value }))}
                          placeholder="例: 関西弁で話して / もっと厳しく叱って / ツンデレ風に"
                          className="w-full bg-white border border-gray-200 rounded-lg p-2.5 text-xs focus:outline-none focus:ring-2 focus:ring-opacity-50 resize-none shadow-inner"
                          rows={2}
                          style={{ '--tw-ring-color': 'var(--active-color)' } as any}
                        />
                      </div>

                      {/* 画像アップロード */}
                      <div className="flex justify-end">
                        <label className={`text-[10px] font-bold px-3 py-1.5 rounded-full cursor-pointer transition-colors bg-white shadow-sm border border-${char.themeColor}-200 ${char.textColor} hover:bg-${char.themeColor}-100 flex items-center gap-1`}>
                          📸 画像を変更する
                          <input 
                            type="file" 
                            accept="image/*" 
                            className="hidden"
                            onChange={(e) => {
                              const file = e.target.files?.[0];
                              if (file) {
                                const url = URL.createObjectURL(file);
                                setCustomAvatars(prev => ({ ...prev, [charKey]: url }));
                              }
                            }}
                          />
                        </label>
                      </div>
                    </div>
                  )}
                </div>
              );
            })}
          </div>
        </div>
      </div>
    </motion.div>
  );

  return (
    <div className="flex justify-center items-center min-h-screen bg-gray-200 p-0 md:p-4" style={{ '--active-color': activeChar.textColor } as any}>
      {/* スマホ枠のモック */}
      <div className="w-full max-w-[400px] h-[100dvh] md:h-[850px] md:rounded-[40px] bg-white shadow-2xl relative flex flex-col overflow-hidden border-0 md:border-[8px] border-gray-900">
        
        {/* Global Header */}
        <div className="bg-white pt-12 pb-3 px-5 shadow-sm z-20 flex justify-between items-center relative">
          <motion.div 
            key={streak}
            initial={{ scale: 1.2, color: '#f97316' }}
            animate={{ scale: 1, color: '#f97316' }}
            className="flex items-center gap-1.5 bg-orange-50 px-3 py-1.5 rounded-full"
          >
            <Flame size={16} className="text-orange-500" />
            <span className="text-sm font-extrabold text-orange-600">{streak}日連続</span>
          </motion.div>

          <div className="flex items-center gap-1.5 bg-yellow-50 px-3 py-1.5 rounded-full">
            <Coins size={16} className="text-yellow-500" />
            <span className="text-sm font-extrabold text-yellow-600">¥{virtualSavings.toLocaleString()}</span>
          </div>
        </div>

        {/* Main Content Area */}
        <div className="flex-1 overflow-hidden relative">
          <AnimatePresence mode="wait">
            {activeTab === 'home' && renderHome()}
            {activeTab === 'report' && renderReport()}
            {activeTab === 'settings' && renderSettings()}
          </AnimatePresence>
        </div>

        {/* Bottom Navigation */}
        <div className="bg-white border-t border-gray-100 px-6 py-2 pb-6 md:pb-4 flex justify-between items-center z-20">
          <NavButton 
            icon={MessageCircle} 
            label="チャット" 
            isActive={activeTab === 'home'} 
            onClick={() => setActiveTab('home')} 
            activeColor={activeChar.textColor}
          />
          <NavButton 
            icon={BarChart3} 
            label="レポート" 
            isActive={activeTab === 'report'} 
            onClick={() => setActiveTab('report')} 
            activeColor={activeChar.textColor}
          />
          <NavButton 
            icon={Settings} 
            label="設定" 
            isActive={activeTab === 'settings'} 
            onClick={() => setActiveTab('settings')} 
            activeColor={activeChar.textColor}
          />
        </div>
      </div>
    </div>
  );
}

// --- ボトムナビゲーションボタン ---
function NavButton({ icon: Icon, label, isActive, onClick, activeColor }: any) {
  return (
    <button 
      onClick={onClick}
      className="flex flex-col items-center justify-center p-2 w-16 relative"
    >
      <div className={`transition-colors duration-200 ${isActive ? activeColor : 'text-gray-400'}`}>
        <Icon size={24} strokeWidth={isActive ? 2.5 : 2} />
      </div>
      <span className={`text-[10px] mt-1 font-medium transition-colors duration-200 ${isActive ? 'text-gray-900' : 'text-gray-400'}`}>
        {label}
      </span>
      {isActive && (
        <motion.div 
          layoutId="navIndicator"
          className="absolute -top-2 w-8 h-1 rounded-full bg-current opacity-20"
          style={{ color: 'var(--active-color)' }}
        />
      )}
    </button>
  );
}
