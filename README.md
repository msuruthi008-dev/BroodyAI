# BroodyAI
Building BroodyAI — a savage AI chat app with real-time news, study help, and business advice for students
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BroodyAI 😎</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; background: #0d0d0d; }
        #root { width: 100%; height: 100vh; }
    </style>
</head>
<body>
    <div id="root"></div>
    <script type="text/babel">
const { useState, useRef, useEffect } = React;

const modeColors = {
  news: { accent: "#fbbf24", label: "🌍 World News" },
  study: { accent: "#4fc3f7", label: "📚 Study Mode" },
  business: { accent: "#81c784", label: "💰 Business Mode" },
  savage: { accent: "#ff6b6b", label: "😎 Savage Mode" },
  default: { accent: "#bb86fc", label: "🤖 BroodyAI" },
};

function detectMode(text) {
  const t = text.toLowerCase();
  if (/news|latest|update|current|today|happened|world|country|president|minister|war|election|score|match|net worth|billion|trillion|stocks|weather|breaking/.test(t)) return "news";
  if (/study|exam|doubt|subject|class|college|learn|syllabus|math|science|history|physics|chemistry|biology|english|formula|concept/.test(t)) return "study";
  if (/business|startup|money|invest|profit|idea|income|app|product|market|sell|brand|entrepreneur/.test(t)) return "business";
  return "savage";
}

function BroodyAI() {
  const [messages, setMessages] = useState([
    {
      role: "assistant",
      content: "Oh look, you finally showed up 🙄\n\nBroodyAI here — your savage, brutally honest best friend 😎🔥\n\n🌍 World news? I'll roast it while telling you facts\n📚 Study doubt? Roast + explain\n💰 Business idea? Savage advice\n😏 Just wanna chat? Prepare yourself\n\nWhat do you want? Think carefully 😏",
      mode: "default",
    },
  ]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const [currentMode, setCurrentMode] = useState("default");
  const bottomRef = useRef(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages, loading]);

  async function sendMessage() {
    if (!input.trim() || loading) return;
    const userText = input.trim();
    const mode = detectMode(userText);
    setCurrentMode(mode);
    setInput("");

    const newMessages = [...messages, { role: "user", content: userText, mode }];
    setMessages(newMessages);
    setLoading(true);

    try {
      const apiMessages = newMessages.map((m) => ({ role: m.role, content: m.content }));
      const response = await fetch("/api/chat", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ messages: apiMessages }),
      });
      const data = await response.json();
      setMessages([...newMessages, { role: "assistant", content: data.reply || "Bro something broke 😅 Try again!", mode }]);
    } catch {
      setMessages([...newMessages, { role: "assistant", content: "Bro my brain crashed 😂 Try again!", mode: "savage" }]);
    } finally {
      setLoading(false);
    }
  }

  function handleKey(e) {
    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      sendMessage();
    }
  }

  const palette = modeColors[currentMode] || modeColors.default;

  return (
    <div style={{ minHeight: "100vh", background: "#0d0d0d", display: "flex", flexDirection: "column", alignItems: "center" }}>
      <div style={{ width: "100%", maxWidth: 600, padding: "20px 20px 12px", borderBottom: `2px solid ${palette.accent}22`, position: "sticky", top: 0, background: "#0d0d0d", zIndex: 10 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <div style={{ width: 44, height: 44, borderRadius: "50%", background: `linear-gradient(135deg, ${palette.accent}, #7c3aed)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, boxShadow: `0 0 16px ${palette.accent}55` }}>😎</div>
          <div>
            <div style={{ color: "#fff", fontWeight: 800, fontSize: 20 }}>BroodyAI</div>
            <div style={{ color: palette.accent, fontSize: 12, fontWeight: 500 }}>{palette.label}</div>
          </div>
          <div style={{ marginLeft: "auto", width: 8, height: 8, borderRadius: "50%", background: loading ? "#fbbf24" : "#4ade80", boxShadow: `0 0 8px ${loading ? "#fbbf24" : "#4ade80"}` }} />
        </div>
      </div>

      <div style={{ flex: 1, width: "100%", maxWidth: 600, padding: "16px 16px 0", display: "flex", flexDirection: "column", gap: 12, overflowY: "auto" }}>
        {messages.map((msg, i) => {
          const isUser = msg.role === "user";
          const msgPalette = modeColors[msg.mode] || modeColors.default;
          return (
            <div key={i} style={{ display: "flex", justifyContent: isUser ? "flex-end" : "flex-start", alignItems: "flex-end", gap: 8 }}>
              {!isUser && (
                <div style={{ width: 32, height: 32, borderRadius: "50%", background: `linear-gradient(135deg, ${msgPalette.accent}, #7c3aed)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16 }}>😎</div>
              )}
              <div style={{ maxWidth: "78%", padding: "12px 16px", borderRadius: isUser ? "18px 18px 4px 18px" : "18px 18px 18px 4px", background: isUser ? `linear-gradient(135deg, ${msgPalette.accent}cc, #7c3aed99)` : "#1e1e1e", color: "#f1f1f1", fontSize: 14, lineHeight: 1.6, whiteSpace: "pre-wrap", wordBreak: "break-word", border: isUser ? "none" : `1px solid ${msgPalette.accent}22` }}>
                {msg.content}
              </div>
            </div>
          );
        })}
        {loading && (
          <div style={{ display: "flex", alignItems: "flex-end", gap: 8 }}>
            <div style={{ width: 32, height: 32, borderRadius: "50%", background: `linear-gradient(135deg, ${palette.accent}, #7c3aed)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16 }}>😎</div>
            <div style={{ padding: "12px 18px", borderRadius: "18px 18px 18px 4px", background: "#1e1e1e", border: `1px solid ${palette.accent}22`, display: "flex", gap: 5, alignItems: "center" }}>
              {[0, 1, 2].map((j) => (
                <div key={j} style={{ width: 7, height: 7, borderRadius: "50%", background: palette.accent, animation: `bounce 1s ease-in-out ${j * 0.15}s infinite` }} />
              ))}
            </div>
          </div>
        )}
        <div ref={bottomRef} style={{ height: 16 }} />
      </div>

      <div style={{ width: "100%", maxWidth: 600, padding: "12px 16px 20px", background: "#0d0d0d", position: "sticky", bottom: 0 }}>
        <div style={{ display: "flex", gap: 10, alignItems: "flex-end", background: "#1e1e1e", borderRadius: 24, padding: "8px 8px 8px 16px", border: `1.5px solid ${palette.accent}44` }}>
          <textarea value={input} onChange={(e) => setInput(e.target.value)} onKeyDown={handleKey} placeholder="Type anything... dare you 😏" rows={1}
            style={{ flex: 1, background: "transparent", border: "none", outline: "none", color: "#f1f1f1", fontSize: 14, resize: "none", lineHeight: 1.5, padding: "6px 0", maxHeight: 120, fontFamily: "inherit" }}
            onInput={(e) => { e.target.style.height = "auto"; e.target.style.height = Math.min(e.target.scrollHeight, 120) + "px"; }}
          />
          <button onClick={sendMessage} disabled={!input.trim() || loading}
            style={{ width: 40, height: 40, borderRadius: "50%", background: input.trim() && !loading ? `linear-gradient(135deg, ${palette.accent}, #7c3aed)` : "#333", border: "none", cursor: input.trim() && !loading ? "pointer" : "not-allowed", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 18, flexShrink: 0 }}>
            🚀
          </button>
        </div>
        <div style={{ textAlign: "center", marginTop: 8, color: "#444", fontSize: 11 }}>Enter to send • Shift+Enter for new line</div>
      </div>

      <style>{`
        @keyframes bounce { 0%, 100% { transform: translateY(0); opacity: 0.4; } 50% { transform: translateY(-5px); opacity: 1; } }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-thumb { background: #333; border-radius: 2px; }
      `}</style>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<BroodyAI />);
    </script>
</body>
</html>
