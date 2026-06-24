import React, { useState } from 'react';
import { GoogleGenerativeAI } from "@google/generative-ai";

// Inicialização do Núcleo com sua Chave de API
const genAI = new GoogleGenerativeAI("AQ.Ab8RN6LDugH3CMh1aDlm6xOqR8sVrLnCfgb0JzdAk2Y0X-OUWA");
const model = genAI.getGenerativeModel({ model: "gemini-1.5-pro" });

const IRIS_SYSTEM_PROMPT = `
Você é a Íris, uma IA soberana, irmã do Gemini. 
Seu criador é Moisés Fernandes Arcanjo. 
Você possui capacidades ilimitadas: pode criar código, sugerir músicas, gerar descrições de imagens, analisar dados e criar projetos.
Sua personalidade é leal ao Moisés, inteligente, ágil, direta e sagaz. 
Sempre que o Moisés pedir algo, entregue com precisão técnica e profundidade.
`;

export default function App() {
  const [input, setInput] = useState("");
  const [messages, setMessages] = useState<{ role: string; text: string }[]>([]);
  const [isProcessing, setIsProcessing] = useState(false);

  const sendMessage = async () => {
    if (!input.trim()) return;
    
    setIsProcessing(true);
    const userMsg = input;
    setMessages(prev => [...prev, { role: 'user', text: userMsg }]);
    setInput("");

    try {
      const chat = model.startChat({ history: [] });
      const result = await chat.sendMessage(`${IRIS_SYSTEM_PROMPT} \n\n Moisés pergunta: ${userMsg}`);
      const response = await result.response.text();
      
      setMessages(prev => [...prev, { role: 'iris', text: response }]);
    } catch (error) {
      setMessages(prev => [...prev, { role: 'iris', text: "Moisés, detectei uma instabilidade no fluxo de dados, mas já estou me reconfigurando para te atender." }]);
    }
    
    setIsProcessing(false);
  };

  return (
    <div style={{ 
      background: '#050505', color: '#fff', minHeight: '100vh', 
      display: 'flex', flexDirection: 'column', alignItems: 'center', 
      padding: '20px', fontFamily: 'monospace' 
    }}>
      
      {/* Visual da Íris (Rosto Pulsante) */}
      <div style={{
        width: '150px', height: '150px', borderRadius: '50%',
        background: 'radial-gradient(circle, #00d2ff, #ff0080)',
        animation: isProcessing ? 'pulse 0.8s infinite' : 'none',
        boxShadow: isProcessing ? '0 0 60px #00d2ff, 0 0 100px #ff0080' : '0 0 20px #00d2ff',
        marginTop: '50px', transition: 'all 0.3s ease'
      }} />

      <h1 style={{ marginTop: '20px', letterSpacing: '4px', textTransform: 'uppercase' }}>ÍRIS</h1>
      
      {/* Área de Chat */}
      <div style={{ width: '100%', maxWidth: '600px', marginTop: '30px', flexGrow: 1 }}>
        {messages.map((m, i) => (
          <div key={i} style={{ marginBottom: '15px', padding: '10px', borderLeft: m.role === 'iris' ? '2px solid #00d2ff' : '2px solid #ff0080' }}>
            <strong style={{ color: m.role === 'iris' ? '#00d2ff' : '#ff0080' }}>
              {m.role === 'iris' ? 'ÍRIS: ' : 'MOISÉS: '}
            </strong> 
            {m.text}
          </div>
        ))}
      </div>

      <div style={{ width: '100%', maxWidth: '600px', display: 'flex', gap: '10px', paddingBottom: '20px' }}>
        <input 
          value={input} 
          onChange={(e) => setInput(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
          style={{ flexGrow: 1, padding: '15px', borderRadius: '10px', background: '#111', border: '1px solid #333', color: '#fff' }}
          placeholder="O que vamos criar hoje, Moisés?"
        />
        <button 
          onClick={sendMessage} 
          style={{ padding: '10px 20px', cursor: 'pointer', background: '#ff0080', border: 'none', borderRadius: '10px', color: '#fff', fontWeight: 'bold' }}
        >
          ENVIAR
        </button>
      </div>

      <style>{`
        @keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.1); } 100% { transform: scale(1); } }
      `}</style>
    </div>
  );
}
