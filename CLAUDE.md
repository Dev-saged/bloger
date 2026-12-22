# Sport Live 24 — قالب بلوجر

- ملف واحد: `قالب ساجد العبادلة محدث.xml` (Blogger layout v3، RTL عربي).
- الإصدار مذكور في رأس `<b:skin>` (`Version:`) — يُرفع مع كل تعديل جوهري.
- ابدأ كل جلسة بقراءة `.claude/session-handoff.md` و `docs/repo-map.md` فقط.
- الملف كبير (~4400 سطر): ابحث بـ grep عن معرّف الودجت (`id='HTML4'`) أو الصنف (`sl24-`) ثم اقرأ المدى فقط.
- تحقق قبل أي دفع: `xmllint --noout` على الملف + `node --check` لكل سكربت مستخرج.
- ممنوع: سكربتات خارجية مجهولة، كود مشفّر (eval/packer)، معرفات Analytics لغير المالك.

## Token rules (strict)
- Session start: read ONLY `.claude/session-handoff.md` and `docs/repo-map.md`. Never scan the repo.
- Locate code with `Grep "<symbol>" docs/code-index.md` (auto-generated, never Read it whole), then Read the file by line range.
- Never Read a file over 300 lines whole. Never regenerate unchanged content. Targeted edits only.
- Do not use conversation_search or re-read old chats for context: repo-map + handoff are the memory.

