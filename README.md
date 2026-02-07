import React, { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, addDoc, onSnapshot, query, serverTimestamp } from 'firebase/firestore';
import { Upload, FileText, CheckCircle, Clock, AlertCircle, Loader2, Database } from 'lucide-react';

// Firebase Configuration
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'slip-analyzer-app';
const apiKey = ""; // Environment will provide this

export default function App() {
  const [user, setUser] = useState(null);
  const [image, setImage] = useState(null);
  const [base64Image, setBase64Image] = useState(null);
  const [loading, setLoading] = useState(false);
  const [analysisResult, setAnalysisResult] = useState(null);
  const [history, setHistory] = useState([]);
  const [statusMsg, setStatusMsg] = useState('');

  // 1. Initial Auth
  useEffect(() => {
    const initAuth = async () => {
      try {
        await signInAnonymously(auth);
      } catch (err) {
        console.error("Auth error:", err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // 2. Fetch History from Firestore (Simulating Google Sheet Storage)
  useEffect(() => {
    if (!user) return;
    const q = collection(db, 'artifacts', appId, 'public', 'data', 'slips');
    const unsubscribe = onSnapshot(q, (snapshot) => {
      const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      // Sort in memory by timestamp
      data.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));
      setHistory(data);
    }, (err) => console.error("Firestore error:", err));
    return () => unsubscribe();
  }, [user]);

  // Handle Image Selection
  const handleImageChange = (e) => {
    const file = e.target.files[0];
    if (file) {
      setImage(URL.createObjectURL(file));
      const reader = new FileReader();
      reader.onloadend = () => {
        const base64 = reader.result.split(',')[1];
        setBase64Image(base64);
      };
      reader.readAsDataURL(file);
      setAnalysisResult(null);
    }
  };

  // 3. AI Analysis using Gemini
  const analyzeSlip = async () => {
    if (!base64Image) return;
    setLoading(true);
    setStatusMsg('AI กำลังวิเคราะห์สลิป...');

    const prompt = `วิเคราะห์ภาพสลิปการโอนเงินนี้ และดึงข้อมูลออกมาในรูปแบบ JSON ดังนี้:
    {
      "amount": "จำนวนเงิน (ตัวเลขเท่านั้น)",
      "sender": "ชื่อผู้โอน",
      "receiver": "ชื่อผู้รับเงิน/ชื่อบัญชีปลายทาง",
      "date": "วันที่โอน (รูปแบบ DD/MM/YYYY)",
      "time": "เวลาที่โอน"
    }
    ตอบกลับเฉพาะ JSON เท่านั้น`;

    let retries = 0;
    const maxRetries = 5;

    const callApi = async () => {
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{
            parts: [
              { text: prompt },
              { inlineData: { mimeType: "image/png", data: base64Image } }
            ]
          }]
        })
      });

      if (!response.ok) throw new Error('API request failed');
      const result = await response.json();
      const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
      return JSON.parse(text.replace(/```json|```/g, ''));
    };

    while (retries < maxRetries) {
      try {
        const data = await callApi();
        setAnalysisResult(data);
        await saveData(data);
        setLoading(false);
        setStatusMsg('วิเคราะห์และบันทึกข้อมูลเรียบร้อยแล้ว!');
        break;
      } catch (err) {
        retries++;
        if (retries === maxRetries) {
          setLoading(false);
          setStatusMsg('เกิดข้อผิดพลาดในการวิเคราะห์ กรุณาลองใหม่');
        } else {
          await new Promise(res => setTimeout(res, Math.pow(2, retries) * 1000));
        }
      }
    }
  };

  // 4. Save Data to Firestore (Simulating recording to Sheet)
  const saveData = async (data) => {
    if (!user) return;
    try {
      await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'slips'), {
        ...data,
        timestamp: serverTimestamp(),
        userId: user.uid
      });
    } catch (err) {
      console.error("Save error:", err);
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8 font-sans text-slate-900">
      <div className="max-w-4xl mx-auto">
        {/* Header */}
        <header className="mb-8 text-center">
          <h1 className="text-3xl font-bold text-indigo-700 flex items-center justify-center gap-2">
            <FileText className="w-8 h-8" /> Slip AI Analyzer
          </h1>
          <p className="text-slate-500 mt-2">อัปโหลดสลิปเพื่อบันทึกข้อมูลเข้า Google Sheets อัตโนมัติ</p>
        </header>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          {/* Left Column: Upload & Preview */}
          <div className="space-y-6">
            <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
              <h2 className="text-lg font-semibold mb-4 flex items-center gap-2">
                <Upload className="w-5 h-5 text-indigo-500" /> อัปโหลดสลิป
              </h2>
              
              <div 
                className={`relative border-2 border-dashed rounded-xl p-8 text-center transition-all ${image ? 'border-indigo-300 bg-indigo-50' : 'border-slate-300 hover:border-indigo-400'}`}
                onDragOver={(e) => e.preventDefault()}
              >
                {image ? (
                  <div className="relative">
                    <img src={image} alt="Slip Preview" className="max-h-64 mx-auto rounded-lg shadow-md" />
                    <button 
                      onClick={() => {setImage(null); setBase64Image(null); setAnalysisResult(null);}}
                      className="absolute -top-2 -right-2 bg-red-500 text-white p-1 rounded-full shadow-lg"
                    >
                      ×
                    </button>
                  </div>
                ) : (
                  <label className="cursor-pointer flex flex-col items-center">
                    <div className="bg-indigo-100 p-4 rounded-full mb-3">
                      <Upload className="w-8 h-8 text-indigo-600" />
                    </div>
                    <span className="text-slate-600 font-medium">คลิกหรือลากไฟล์ภาพมาที่นี่</span>
                    <span className="text-slate-400 text-sm mt-1">รองรับ JPG, PNG</span>
                    <input type="file" className="hidden" onChange={handleImageChange} accept="image/*" />
                  </label>
                )}
              </div>

              <button
                onClick={analyzeSlip}
                disabled={!base64Image || loading}
                className={`w-full mt-6 py-3 rounded-xl font-bold text-white shadow-lg transition-all flex items-center justify-center gap-2 ${!base64Image || loading ? 'bg-slate-300 cursor-not-allowed' : 'bg-indigo-600 hover:bg-indigo-700 active:scale-95'}`}
              >
                {loading ? <Loader2 className="w-5 h-5 animate-spin" /> : <CheckCircle className="w-5 h-5" />}
                {loading ? 'กำลังประมวลผล...' : 'วิเคราะห์และบันทึกข้อมูล'}
              </button>

              {statusMsg && (
                <p className={`mt-4 text-center text-sm font-medium ${statusMsg.includes('ผิดพลาด') ? 'text-red-500' : 'text-green-600'}`}>
                  {statusMsg}
                </p>
              )}
            </div>

            {/* Analysis Result Display */}
            {analysisResult && (
              <div className="bg-white p-6 rounded-2xl shadow-sm border border-emerald-100 bg-emerald-50/30">
                <h2 className="text-lg font-semibold mb-4 text-emerald-800 flex items-center gap-2">
                  <Database className="w-5 h-5" /> ข้อมูลที่ดึงได้ (JSON)
                </h2>
                <div className="space-y-3">
                  <div className="flex justify-between border-b border-emerald-100 pb-2">
                    <span className="text-slate-500">จำนวนเงิน:</span>
                    <span className="font-bold text-indigo-700">{analysisResult.amount} บาท</span>
                  </div>
                  <div className="flex justify-between border-b border-emerald-100 pb-2">
                    <span className="text-slate-500">ผู้โอน:</span>
                    <span className="font-medium">{analysisResult.sender}</span>
                  </div>
                  <div className="flex justify-between border-b border-emerald-100 pb-2">
                    <span className="text-slate-500">ผู้รับ:</span>
                    <span className="font-medium">{analysisResult.receiver}</span>
                  </div>
                  <div className="flex justify-between border-b border-emerald-100 pb-2">
                    <span className="text-slate-500">วันที่:</span>
                    <span className="font-medium">{analysisResult.date} {analysisResult.time}</span>
                  </div>
                </div>
              </div>
            )}
          </div>

          {/* Right Column: History/Sheet Preview */}
          <div className="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 h-fit">
            <h2 className="text-lg font-semibold mb-4 flex items-center gap-2">
              <Clock className="w-5 h-5 text-indigo-500" /> ประวัติการบันทึก (จำลอง Google Sheet)
            </h2>
            
            <div className="space-y-4 max-h-[600px] overflow-y-auto pr-2">
              {history.length === 0 ? (
                <div className="text-center py-12 text-slate-400">
                  <AlertCircle className="w-12 h-12 mx-auto mb-3 opacity-20" />
                  <p>ยังไม่มีข้อมูลที่ถูกบันทึก</p>
                </div>
              ) : (
                history.map((item) => (
                  <div key={item.id} className="p-4 rounded-xl border border-slate-100 bg-slate-50 hover:bg-white hover:shadow-md transition-all text-sm">
                    <div className="flex justify-between items-start mb-2">
                      <span className="font-bold text-indigo-600 text-base">{item.amount} ฿</span>
                      <span className="text-[10px] text-slate-400">
                        {item.timestamp?.toDate().toLocaleString('th-TH') || 'กำลังบันทึก...'}
                      </span>
                    </div>
                    <div className="grid grid-cols-2 gap-2 text-slate-600">
                      <div><p className="text-[10px] uppercase text-slate-400">จาก</p> {item.sender}</div>
                      <div><p className="text-[10px] uppercase text-slate-400">ถึง</p> {item.receiver}</div>
                    </div>
                  </div>
                ))
              )}
            </div>
          </div>
        </div>

        <footer className="mt-12 text-center text-slate-400 text-sm">
          <p>หมายเหตุ: ในเวอร์ชันใช้งานจริง สามารถใช้ Webhook เชื่อมต่อ Firestore เข้ากับ Google Sheets ได้โดยตรง</p>
        </footer>
      </div>
    </div>
  );
}

