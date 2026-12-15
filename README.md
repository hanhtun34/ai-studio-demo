# AI Studio Demo

မြန်မာလို AI chat demo ပါ။ ကိုယ့် Gemini API key ကိုယ်ထည့်သုံးရတဲ့ (BYOK) static web app ဖြစ်ပါတယ်။

**Live:** https://hanhtun34.github.io/ai-studio-demo/

## သုံးနည်း

1. [Google AI Studio](https://aistudio.google.com/apikey) မှာ အလကား Gemini API key ယူပါ။
2. Demo ကိုဖွင့်ပြီး Settings မှာ key ထည့်ပါ။
3. Nova သို့မဟုတ် character တစ်ခုခုနဲ့ စကားပြောပါ။

## Privacy

- Server မရှိပါ။ Key နဲ့ chat တွေက သင့် browser `localStorage` ထဲမှာပဲ သိမ်းထားပါတယ်။
- မေးခွန်းနဲ့ chat history ကို Google Gemini API ကိုပဲ တိုက်ရိုက်ပို့ပါတယ်။
- Shared/public computer မှာ သုံးပြီးရင် Settings ထဲက key ကို ဖျက်ပါ။
- ပိုစိတ်ချရအောင် Google Cloud Console မှာ key ကို HTTP referrer `https://hanhtun34.github.io/*` နဲ့ ကန့်သတ်ထားနိုင်ပါတယ်။

## Deployment

Single `index.html` ဖိုင်ပဲ ဖြစ်လို့ GitHub Pages သို့မဟုတ် static host တိုင်းမှာ တင်လို့ရပါတယ်။ Build မလိုပါ။

## License

MIT — [LICENSE](LICENSE) ကြည့်ပါ။
