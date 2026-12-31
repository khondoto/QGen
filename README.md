# প্রশ্নপত্র জেনারেটর
হাজী আহমাদ আলী কামিল মাদ্রাসা, সিরাজগঞ্জ

## দুটি রিপজিটরি লাগবে
| রিপজিটরি | ধরন | কী থাকবে |
|---|---|---|
| `question-generator` | Public | শুধু অ্যাপের ফাইল |
| `question-archive` | **Private** | প্রশ্নপত্রের PDF, Word ও তথ্য |

GitHub Free-তে Pages কেবল Public রিপজিটরিতে চলে। তাই **কোনো প্রশ্নপত্র অ্যাপের রিপজিটরিতে আপলোড করবেন না।**

## ১. অ্যাপ চালু করা
1. github.com-এ `question-generator` নামে Public রিপজিটরি খুলুন।
2. **Add file → Upload files** থেকে এই ফোল্ডারের সব ফাইল আর `vendor` ফোল্ডার টেনে দিন, তারপর **Commit changes**। (ফোল্ডার আপলোড কম্পিউটার থেকে করুন।)
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**।
4. কয়েক মিনিট পর `https://<ইউজারনেম>.github.io/question-generator/` খুলুন।

## ২. আর্কাইভ তৈরি
1. `question-archive` নামে **Private** রিপজিটরি খুলুন, **Add a README file** টিক দিন।
2. প্রোফাইল ছবি → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**।
3. মেয়াদ দিন। **Only select repositories** থেকে শুধু `question-archive` বাছুন।
4. **Repository permissions → Contents → Read and write**। টোকেন তৈরি করে কপি করুন।
5. অ্যাপের **আর্কাইভ** ট্যাবে ইউজারনেম, `question-archive` ও টোকেন দিন।

প্রশ্নপত্র চূড়ান্ত হলে **আর্কাইভে রাখুন** চাপুন। **আর্কাইভে রাখুন** নতুন ফোল্ডার বানায়। আর্কাইভ থেকে **এডিট** করে খুললে **আর্কাইভ হালনাগাদ করুন** একই ফোল্ডার বদলে দেয়।
`archive/<বছর>/<বিষয়-পত্র-পরীক্ষা>/<তারিখ_সময়>/` → `question.pdf`, `question.docx`, `answer.pdf`, `answer.docx`, `data.json`

## জেনে রাখুন
- খসড়া ও ড্রপডাউনের তথ্য প্রতিটি ডিভাইসের ব্রাউজারে আলাদা থাকে। অন্য ডিভাইসে কাজ করতে আর্কাইভ থেকে **সম্পাদনার জন্য খুলুন**।
- টোকেনের মেয়াদ শেষ হলে নতুন টোকেন দিতে হবে।
- টোকেন বা API key কখনো রিপজিটরির কোনো ফাইলে লিখবেন না।
- ছবি দেখে ফরম্যাট মেলাতে Anthropic API key লাগে (console.anthropic.com, আলাদা খরচ)। না দিলে হাতে বাছাই করে ফরম্যাট ঠিক করা যায়।
- Word ফাইলের জন্য কম্পিউটারে Noto Serif Bengali ফন্ট ইনস্টল রাখুন।
- **ডিলিট** করলে ফাইল আর্কাইভ থেকে সরে যায়, তবে GitHub-এর commit history-তে থেকে যায়।
