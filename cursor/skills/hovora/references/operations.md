# HOVORA operations reference

Generated from the operation catalog (release 0.0.31, 299 operations). REST base URL: `https://hovora.ai`. Over MCP call `hovora_execute` with the operation `id`; over REST send `METHOD path` with `Authorization: Bearer $HOVORA_API_KEY`.

Line format: `id` · METHOD `path` · required scopes · risk · summary (EN / UA). Risk grows read → write → destructive → spend; `spend` operations also need `billing:spend`. Minimum key role by default: read → viewer, write → manager, destructive and spend → owner; operations that differ show `role ≥ …`.

## agents — Agents, voice, tools / Агенти, голос, інструменти

- `agents_call_dispatcher_run` · POST `/api/v1/org/call-dispatcher/run` · `agents:write` + `billing:spend` · spend · Run the call-summary dispatcher manually / Вручну запустити диспетчер підсумків дзвінків
- `agents_call_guard_get` · GET `/api/v1/org/call-guard` · `agents:read` · read · Auto-redial settings for dropped calls / Налаштування автопередзвону при обриві дзвінка (role ≥ owner)
- `agents_call_guard_log_list` · GET `/api/v1/org/call-guard/log` · `agents:read` · read · Auto-redial log / Журнал автопередзвонів (role ≥ owner)
- `agents_call_guard_update` · PUT `/api/v1/org/call-guard` · `agents:write` · write · Change the auto-redial settings for dropped calls / Змінити налаштування автопередзвону при обриві дзвінка (role ≥ owner)
- `agents_card_get` · GET `/api/v1/org/agent-card` · `agents:read` · read · Agent card: status, voice, knowledge base size, phone numbers, remaining minutes / Картка агента: статус, голос, обсяг бази знань, номери, залишок хвилин (role ≥ manager)
- `agents_config_get` · GET `/api/v1/org/agent-config` · `agents:read` · read · Public view of the synchronized voice agent configuration / Публічний зріз синхронізованої конфігурації голосового агента (role ≥ owner)
- `agents_create` · POST `/api/v1/agents` · `agents:write` · write · Create an agent (voice, widget or messaging) / Створити агента (voice, widget або messaging) (role ≥ owner)
- `agents_delete` · DELETE `/api/v1/agents/:id` · `agents:write` · destructive · Delete an agent / Видалити агента
- `agents_graph_get` · GET `/api/v1/agents/graph` · `agents:read` · read · Agents graph: agents, knowledge bases, channels and the links between them / Граф агентів: агенти, бази знань, канали та зв'язки між ними
- `agents_guide_chat` · POST `/api/v1/org/guide/chat` · `agents:write` · write · Text «Guide» interview: the next reply and the collected business profile / Текстове інтерв'ю «Гід»: наступна репліка та зібраний профіль бізнесу (role ≥ owner)
- `agents_guide_questions` · GET `/api/v1/org/guide/questions` · `agents:read` · read · «Guide» interview questions for collecting the business profile / Питання інтерв'ю «Гід» для збору профілю бізнесу (role ≥ owner)
- `agents_guide_submit` · POST `/api/v1/org/guide/submit` · `agents:write` + `outbound:write` · write · Apply the business profile: create the agent team and collect knowledge from the website / Застосувати профіль бізнесу: створити команду агентів і зібрати знання з сайту (role ≥ owner)
- `agents_knowledge_bases_set` · PUT `/api/v1/agents/:id/knowledge-bases` · `agents:write` · write · Set the knowledge bases linked to an agent / Задати набір баз знань агента (role ≥ owner)
- `agents_list` · GET `/api/v1/agents` · `agents:read` · read · List organization agents (voice, widget, messaging) / Список агентів організації (голосові, віджет, месенджери)
- `agents_org_create` · POST `/api/v1/org/agents` · `agents:write` · write · Create a voice agent (language, voice) / Створити голосового агента (мова, голос) (role ≥ owner)
- `agents_org_delete` · DELETE `/api/v1/org/agents/:id` · `agents:write` · destructive · Delete a voice agent / Видалити голосового агента
- `agents_org_list` · GET `/api/v1/org/agents` · `agents:read` · read · List voice agents with language, voice and status / Список голосових агентів з мовою, голосом і статусом (role ≥ owner)
- `agents_org_tools_list` · GET `/api/v1/agent-tools` · `agents:read` · read · Organization-level voice agent tools (enabled/disabled) / Інструменти голосового агента на рівні організації (вимкнено/увімкнено)
- `agents_org_tools_update` · PUT `/api/v1/agent-tools` · `agents:write` · write · Enable or disable agent tools for the whole organization / Увімкнути або вимкнути інструменти агента для всієї організації (role ≥ owner)
- `agents_org_update` · PATCH `/api/v1/org/agents/:id` · `agents:write` · write · Change the name, language or voice of a voice agent / Змінити назву, мову або голос голосового агента (role ≥ owner)
- `agents_presets_list` · GET `/api/v1/org/agents/presets` · `agents:read` · read · Ready-made agent roles and niches for building a team / Готові ролі агентів і ніші для створення команди (role ≥ owner)
- `agents_prompt_get` · GET `/api/v1/org/agent-prompt` · `agents:read` · read · Read the current system prompt of an agent / Прочитати поточний системний промпт агента (role ≥ owner)
- `agents_prompt_preview` · POST `/api/v1/org/agents/prompt-preview` · `agents:read` · read · Preview the generated prompt for a role and niche / Попередній перегляд згенерованого промпта для ролі та ніші (role ≥ owner)
- `agents_prompt_update` · PUT `/api/v1/org/agent-prompt` · `agents:write` · destructive · Replace an agent's system prompt (new live version) / Замінити системний промпт агента (нова live-версія)
- `agents_speech_get` · GET `/api/v1/org/speech` · `agents:read` · read · Agent speech settings: voice, language, speed, pronunciation / Налаштування мовлення агента: голос, мова, швидкість, вимова
- `agents_speech_update` · PUT `/api/v1/org/speech` · `agents:write` · write · Change the agent speech settings / Змінити налаштування мовлення агента (role ≥ owner)
- `agents_team_create` · POST `/api/v1/org/agents/team` · `agents:write` · write · Create a team of agents by role with ready-made prompts / Створити команду агентів за ролями з готовими промптами (role ≥ owner)
- `agents_tool_catalog_list` · GET `/api/v1/billing/agent-tools` · `agents:read` · read · Agent tool catalog with pricing / Каталог інструментів агента з вартістю
- `agents_tool_settings_get` · GET `/api/v1/org/agent-tool-settings` · `agents:read` · read · Agent tool texts and culture lines / Тексти інструментів агента та культурні репліки
- `agents_tool_settings_update` · PUT `/api/v1/org/agent-tool-settings` · `agents:write` · destructive · Replace agent tool texts and culture lines / Замінити тексти інструментів агента та культурні репліки
- `agents_tools_set` · PUT `/api/v1/agents/:id/tools` · `agents:write` · write · Set the tool list of a specific agent / Задати перелік інструментів конкретного агента (role ≥ owner)
- `agents_tuning_dictate` · POST `/api/v1/org/tuning/dictate` · `agents:write` · write · Dictate an edit: an LLM turns the instruction into an agent change and applies it at once / Продиктувати правку: LLM перетворює вказівку на зміну агента і одразу застосовує (role ≥ owner)
- `agents_tuning_feed` · GET `/api/v1/org/tuning/feed` · `agents:read` · read · Feed of recent calls with agent improvement suggestions / Стрічка останніх дзвінків із пропозиціями покращень агента (role ≥ manager)
- `agents_tuning_reviewed` · POST `/api/v1/org/tuning/reviewed` · `agents:write` · write · Mark a call summary as reviewed / Позначити підсумок дзвінка як переглянутий (role ≥ owner)
- `agents_tuning_suggestion_apply` · POST `/api/v1/org/tuning/suggestions/:id/apply` · `agents:write` · write · Apply an agent improvement suggestion / Застосувати пропозицію покращення агента (role ≥ owner)
- `agents_tuning_suggestion_dismiss` · POST `/api/v1/org/tuning/suggestions/:id/dismiss` · `agents:write` · write · Dismiss an agent improvement suggestion / Відхилити пропозицію покращення агента (role ≥ owner)
- `agents_update` · PATCH `/api/v1/agents/:id` · `agents:write` · write · Rename an agent or change its status / Змінити назву або статус агента (role ≥ owner)
- `agents_voice_kb_sync` · POST `/api/v1/org/voice-kb/sync` · `agents:write` · write · Manually sync the knowledge base and products to the xAI collection / Вручну синхронізувати базу знань і товари в колекцію xAI (role ≥ owner)
- `agents_voice_kb_test` · POST `/api/v1/org/voice-lab/kb-test` · `agents:read` · read · Check what the agent finds in the product base for a customer query / Перевірити, що агент знаходить у базі товарів за запитом клієнта
- `agents_voice_ready_get` · GET `/api/v1/org/voice-ready` · `agents:read` · read · Whether the organization is ready for voice calls (plan, minute balance) / Чи готова організація до голосових розмов (тариф, баланс хвилин)
- `agents_voice_sample_get` · GET `/api/v1/org/voice-lab/samples/:voiceId` · `agents:read` · read · Download a voice sample audio file / Завантажити аудіо-зразок голосу (REST only (binary))
- `agents_voice_samples_list` · GET `/api/v1/org/voice-lab/samples` · `agents:read` · read · Available pre-recorded voice samples / Доступні записані зразки голосів
- `agents_voices_list` · GET `/api/v1/org/voices` · `agents:read` · read · Catalog of voices for agents / Каталог голосів для агентів
- `agents_widget_tools_list` · GET `/api/v1/org/widget-tools` · `agents:read` · read · Widget tools: selection flags, cost and plan availability / Інструменти віджета: прапорці вибору, вартість і доступність за тарифом

## knowledge — Knowledge base / База знань

- `kb_faq_bulk_create` · POST `/api/v1/kb/faq/bulk` · `knowledge:write` · write · Create several FAQ entries in one request / Додати кілька записів FAQ за один запит
- `kb_faq_create` · POST `/api/v1/kb/faq` · `knowledge:write` · write · Create a FAQ entry / Додати запис FAQ
- `kb_faq_delete` · DELETE `/api/v1/kb/faq/:id` · `knowledge:write` · destructive · Delete a FAQ entry / Видалити запис FAQ
- `kb_faq_list` · GET `/api/v1/kb/faq` · `knowledge:read` · read · List knowledge base FAQ entries / Список FAQ (питання-відповідь) бази знань
- `kb_faq_update` · PATCH `/api/v1/kb/faq/:id` · `knowledge:write` · write · Update a FAQ entry / Оновити запис FAQ
- `kb_files_delete` · DELETE `/api/v1/kb/files/:id` · `knowledge:write` · destructive · Delete a knowledge base file / Видалити файл бази знань
- `kb_files_get` · GET `/api/v1/kb/files/:id` · `knowledge:read` · read · Get a knowledge base file including its content / Отримати файл бази знань разом із вмістом
- `kb_files_list` · GET `/api/v1/kb/files` · `knowledge:read` · read · List knowledge base files (without content) / Список файлів бази знань (без вмісту)
- `kb_files_update` · PATCH `/api/v1/kb/files/:id` · `knowledge:write` · write · Update a knowledge base file (name, content, scope) / Оновити файл бази знань (назва, вміст, scope)
- `kb_files_upload` · POST `/api/v1/kb/files` · `knowledge:write` · write · Upload a file to the knowledge base (md, txt, csv, json, xlsx, xls) / Завантажити файл у базу знань (md, txt, csv, json, xlsx, xls)
- `kb_notes_create` · POST `/api/v1/kb/notes` · `knowledge:write` · write · Create a knowledge base note / Додати нотатку в базу знань
- `kb_notes_delete` · DELETE `/api/v1/kb/notes/:id` · `knowledge:write` · destructive · Delete a knowledge base note / Видалити нотатку бази знань
- `kb_notes_list` · GET `/api/v1/kb/notes` · `knowledge:read` · read · List knowledge base notes / Список нотаток бази знань
- `kb_notes_update` · PATCH `/api/v1/kb/notes/:id` · `knowledge:write` · write · Update a knowledge base note / Оновити нотатку бази знань
- `kb_products_import` · POST `/api/v1/kb/import` · `knowledge:write` · destructive · Import a price list (xlsx/csv) into the knowledge base; replaces all products by default / Імпортувати прайс (xlsx/csv) у базу знань; за замовчуванням замінює всі товари
- `kb_products_list` · GET `/api/v1/kb/products` · `knowledge:read` · read · List knowledge base price-list positions (paginated) / Список позицій прайсу бази знань (з пагінацією)
- `kb_products_search` · GET `/api/v1/kb/products/search` · `knowledge:read` · read · Search products in the knowledge base price list / Пошук товарів у прайсі бази знань
- `kb_status_get` · GET `/api/v1/kb/status` · `knowledge:read` · read · Knowledge base status: product count and readiness / Стан бази знань: кількість товарів і готовність
- `knowledge_bases_create` · POST `/api/v1/knowledge-bases` · `knowledge:write` · write · Create a knowledge base / Створити базу знань (role ≥ owner)
- `knowledge_bases_delete` · DELETE `/api/v1/knowledge-bases/:id` · `knowledge:write` · destructive · Delete a knowledge base / Видалити базу знань
- `knowledge_bases_list` · GET `/api/v1/knowledge-bases` · `knowledge:read` · read · List the organization's knowledge bases / Список баз знань організації
- `knowledge_bases_update` · PATCH `/api/v1/knowledge-bases/:id` · `knowledge:write` · write · Update a knowledge base / Оновити базу знань (role ≥ owner)
- `knowledge_crawl_get` · GET `/api/v1/org/knowledge/crawl/:jobId` · `knowledge:read` · read · Status of a website knowledge crawl job / Стан завдання збору знань із сайту (role ≥ owner)
- `knowledge_crawl_start` · POST `/api/v1/org/knowledge/crawl` · `knowledge:write` + `outbound:write` · write · Start collecting knowledge from the company website / Запустити збір знань із сайту компанії (role ≥ owner)
- `knowledge_price_feed_sync` · POST `/api/v1/org/price-feed/sync` · `knowledge:write` · destructive · Sync the price list from the connected feed now / Синхронізувати прайс із підключеного фіда зараз
- `knowledge_proposals_accept` · POST `/api/v1/org/knowledge/proposals/accept` · `knowledge:write` · write · Accept knowledge proposals into the knowledge base / Прийняти пропозиції знань у базу знань (role ≥ owner)
- `knowledge_proposals_list` · GET `/api/v1/org/knowledge/proposals` · `knowledge:read` · read · List knowledge proposals produced by a website crawl / Список пропозицій знань після збору з сайту (role ≥ owner)
- `knowledge_proposals_reject` · POST `/api/v1/org/knowledge/proposals/reject` · `knowledge:write` · write · Reject knowledge proposals / Відхилити пропозиції знань (role ≥ owner)

## calls — Calls / Дзвінки

- `calls_dashboard_get` · GET `/api/v1/dashboard` · `calls:read` · read · Dashboard summary: calls, bookings, saved clients, minutes balance / Зведення дашборда: дзвінки, записи, збережені клієнти, баланс хвилин
- `calls_get` · GET `/api/v1/calls/:id` · `calls:read` · read · Get call details with transcript and recording link / Деталі дзвінка з транскриптом і посиланням на запис (role ≥ manager)
- `calls_get_recording` · GET `/api/v1/org/calls/:id/recording` · `calls:read` · read · Download the call audio recording (binary response) / Завантажити аудіозапис дзвінка (бінарна відповідь) (role ≥ manager; REST only (binary))
- `calls_list` · GET `/api/v1/calls` · `calls:read` · read · List the organization's calls with filters and pagination / Список дзвінків організації з фільтрами та пагінацією (role ≥ manager)
- `calls_record` · POST `/api/v1/calls` · `calls:write` + `billing:spend` + `outbound:write` · spend · Record a completed call and debit prepaid minutes / Зафіксувати завершений дзвінок і списати хвилини з балансу

## leads — Leads / Ліди та заявки

- `calendar_booking_cancel` · POST `/api/v1/calendar/bookings/:id/cancel` · `leads:write` · destructive · Cancel a booking / Скасувати запис
- `calendar_booking_create` · POST `/api/v1/calendar/bookings` · `leads:write` · write · Book a client into the calendar / Записати клієнта в календар (role ≥ owner)
- `calendar_booking_get` · GET `/api/v1/calendar/bookings/:id` · `leads:read` · read · One client booking with its change history / Один запис клієнта з історією змін (role ≥ manager)
- `calendar_booking_reschedule` · POST `/api/v1/calendar/bookings/:id/reschedule` · `leads:write` · write · Move a booking to another time / Перенести запис на інший час (role ≥ owner)
- `calendar_bookings_list` · GET `/api/v1/calendar/bookings` · `leads:read` · read · Client bookings (upcoming, past or cancelled) / Записи клієнтів (майбутні, минулі або скасовані) (role ≥ manager)
- `leads_analysis_policy_get` · GET `/api/v1/analysis-policy` · `leads:read` · read · Current conversation AI analysis policy (charge mode, caps) / Поточна політика AI-аналізу розмов (режим оплати, ліміти) (role ≥ owner; flag all_leads_v1)
- `leads_analysis_policy_init` · POST `/api/v1/analysis-policy/initialization` · `leads:write` · write · Initialize the AI analysis policy (select the rate card) / Ініціалізувати політику AI-аналізу (вибір тарифної картки) (role ≥ owner; flag all_leads_v1)
- `leads_analysis_policy_update` · PUT `/api/v1/analysis-policy` · `leads:write` + `billing:spend` · spend · Change the AI analysis policy: auto analysis, spend caps, charge mode / Змінити політику AI-аналізу: автоаналіз, ліміти витрат, режим оплати (flag all_leads_v1)
- `leads_business_lead_create` · POST `/api/v1/business-leads` · `leads:write` · write · Create a business lead manually / Створити бізнес-лід вручну (role ≥ owner; flag all_leads_v1)
- `leads_context_get` · GET `/api/v1/all-leads/context` · `leads:read` · read · All Leads context: organization time zone and available capabilities / Контекст All Leads: часовий пояс організації та доступні можливості (role ≥ owner; flag all_leads_v1)
- `leads_conversion_goals_get` · GET `/api/v1/conversion-goals` · `leads:read` · read · Current conversion goals configuration / Поточна конфігурація цілей конверсії (role ≥ owner; flag all_leads_v1)
- `leads_conversion_goals_init` · POST `/api/v1/conversion-goals/initialization` · `leads:write` · write · Initialize conversion goals (first-time setup) / Ініціалізувати цілі конверсії (перше створення) (role ≥ owner; flag all_leads_v1)
- `leads_conversion_goals_update` · PUT `/api/v1/conversion-goals` · `leads:write` · write · Replace the conversion goals configuration / Замінити конфігурацію цілей конверсії (role ≥ owner; flag all_leads_v1)
- `leads_forward_get` · GET `/api/v1/org/lead-forward` · `leads:read` · read · Lead-forward settings and recent leads with delivery status / Налаштування пересилання лідів і останні ліди зі статусом доставки (role ≥ manager)
- `leads_forward_retry` · POST `/api/v1/org/lead-forward/leads/:id/retry` · `leads:write` · write · Resend a lead to the configured receiver / Повторно надіслати лід на налаштований приймач
- `leads_forward_update` · PUT `/api/v1/org/lead-forward` · `leads:write` + `outbound:write` · destructive · Change lead receiver URLs and the shared signing secret / Змінити URL приймачів лідів і спільний секрет підпису
- `leads_read_state_update` · PUT `/api/v1/conversations/:id/read-state` · `leads:write` · write · Mark a conversation as read or unread / Позначити розмову прочитаною або непрочитаною (role ≥ owner; flag all_leads_v1)

## analytics — Conversation analytics / Аналітика розмов

- `analytics_agents_list` · GET `/api/v1/org/analytics/agents` · `analytics:read` · read · Organization voice agents with their assigned analytics profile / Голосові агенти організації з призначеним профілем аналітики (role ≥ manager; flag conversation_analytics_v1)
- `analytics_agents_set` · PUT `/api/v1/org/analytics/agents/:voiceAgentId` · `analytics:write` · write · Assign an analytics profile to an agent and turn analysis on/off for it / Призначити агенту профіль аналітики та ввімкнути/вимкнути аналіз для нього (role ≥ owner; flag conversation_analytics_v1)
- `analytics_billing_get` · GET `/api/v1/org/analytics/billing` · `analytics:read` · read · Monthly analytics cost report: minutes, free allowance and amounts / Звіт про вартість AI-аналітики за місяць: хвилини, безкоштовний ліміт, суми (role ≥ manager; flag conversation_analytics_v1)
- `analytics_conversation_qa` · POST `/api/v1/org/analytics/conversations/:analysisId/qa` · `analytics:write` · write · Flag a conversation for manual QA review or clear the flag / Позначити розмову для ручної QA-перевірки або зняти позначку (flag conversation_analytics_v1)
- `analytics_conversations_get` · GET `/api/v1/org/analytics/conversations/:analysisId` · `analytics:read` · read · Conversation details: transcript, metric scores, QA reasons / Деталі розмови: транскрипт, оцінки метрик, QA-причини (role ≥ manager; flag conversation_analytics_v1)
- `analytics_conversations_list` · GET `/api/v1/org/analytics/conversations` · `analytics:read` · read · List analyzed conversations with QA score, call type and lead quality / Список проаналізованих розмов із QA-оцінкою, типом дзвінка та якістю ліда (role ≥ manager; flag conversation_analytics_v1)
- `analytics_dashboard_get` · GET `/api/v1/org/analytics/dashboard` · `analytics:read` · read · Analytics dashboard: conversation counts, average QA score, type breakdown and weakest metrics / Дашборд аналітики: кількість розмов, середній QA-бал, розподіл типів і найслабші метрики (role ≥ manager; flag conversation_analytics_v1)
- `analytics_metrics_create` · POST `/api/v1/org/analytics/metrics` · `analytics:write` · write · Create a custom yes/no scoring metric with your own criteria / Створити власну метрику оцінювання (так/ні) за вашими критеріями (role ≥ owner; flag conversation_analytics_v1)
- `analytics_metrics_delete` · DELETE `/api/v1/org/analytics/metrics/:key` · `analytics:write` · destructive · Archive a custom scoring metric / Архівувати власну метрику оцінювання (flag conversation_analytics_v1)
- `analytics_metrics_list` · GET `/api/v1/org/analytics/metrics` · `analytics:read` · read · List conversation scoring metrics (system and custom) / Список метрик оцінювання розмов (системні та власні) (role ≥ manager; flag conversation_analytics_v1)
- `analytics_metrics_update` · PUT `/api/v1/org/analytics/metrics/:key` · `analytics:write` · write · Update a custom scoring metric (label, instructions, criteria, weight) / Змінити власну метрику оцінювання (назва, інструкція, критерії, вага) (role ≥ owner; flag conversation_analytics_v1)
- `analytics_profiles_create` · POST `/api/v1/org/analytics/profiles` · `analytics:write` · write · Create a scoring profile as a copy of an existing one / Створити профіль оцінювання як копію наявного профілю (role ≥ owner; flag conversation_analytics_v1)
- `analytics_profiles_delete` · DELETE `/api/v1/org/analytics/profiles/:id` · `analytics:write` · destructive · Archive a scoring profile / Архівувати профіль оцінювання (flag conversation_analytics_v1)
- `analytics_profiles_get` · GET `/api/v1/org/analytics/profiles/:id` · `analytics:read` · read · Scoring profile details: thresholds, worlds, metrics with weights / Деталі профілю оцінювання: пороги, світи, метрики з вагами (role ≥ manager; flag conversation_analytics_v1)
- `analytics_profiles_list` · GET `/api/v1/org/analytics/profiles` · `analytics:read` · read · List conversation scoring profiles (system and custom) / Список профілів оцінювання розмов (системні та власні) (role ≥ manager; flag conversation_analytics_v1)
- `analytics_profiles_update` · PUT `/api/v1/org/analytics/profiles/:id` · `analytics:write` · write · Update a scoring profile: name, description, thresholds, worlds, metrics and weights / Змінити профіль оцінювання: назва, опис, пороги, світи, метрики та їх ваги (role ≥ owner; flag conversation_analytics_v1)
- `analytics_settings_get` · GET `/api/v1/org/analytics/settings` · `analytics:read` · read · Conversation analytics settings: enabled state, default profile and per-minute price / Налаштування AI-аналітики розмов: чи ввімкнена, профіль за замовчуванням, ціна за хвилину (role ≥ manager; flag conversation_analytics_v1)
- `analytics_settings_update` · PUT `/api/v1/org/analytics/settings` · `analytics:write` + `billing:spend` · spend · Update analytics settings: turn analysis on/off, default profile, QA notifications / Змінити налаштування AI-аналітики: вмикання аналізу, профіль за замовчуванням, сповіщення QA (flag conversation_analytics_v1)
- `analytics_terms_list` · GET `/api/v1/org/analytics/terms` · `analytics:read` · read · Analytics term lists: competitors, stop promises, key terms / Словники термінів аналітики: конкуренти, заборонені обіцянки, ключові терміни (role ≥ manager; flag conversation_analytics_v1)
- `analytics_terms_set` · PUT `/api/v1/org/analytics/terms/:kind` · `analytics:write` · write · Replace one analytics term list (competitors, stop_promises or key_terms) / Замінити один словник термінів аналітики (competitors, stop_promises або key_terms) (role ≥ owner; flag conversation_analytics_v1)

## channels — Messaging channels / Канали повідомлень

- `channels_client_delete` · DELETE `/api/v1/org/client-channels/:channel` · `channels:write` · destructive · Disconnect a client channel (telegram or sms) / Відключити клієнтський канал (telegram або sms)
- `channels_client_get` · GET `/api/v1/org/client-channels` · `channels:read` · read · Status of client channels: Telegram work account and SMS / Стан клієнтських каналів: Telegram-акаунт і SMS (role ≥ owner)
- `channels_client_sms_set` · PUT `/api/v1/org/client-channels` · `channels:write` · destructive · Connect or update the SMS channel (TurboSMS) / Підключити або оновити SMS-канал (TurboSMS)
- `channels_client_telegram_qr_start` · POST `/api/v1/org/client-channels/telegram/qr-start` · `channels:write` · write · Start QR login of the Telegram work account / Почати вхід у робочий Telegram-акаунт за QR (role ≥ owner)
- `channels_client_telegram_qr_status` · GET `/api/v1/org/client-channels/telegram/qr-status` · `channels:read` · read · Poll the Telegram QR login status / Статус QR-входу в Telegram (опитування) (role ≥ owner)
- `channels_hub_connector_disable` · DELETE `/api/v1/org/messaging/connectors/:id` · `channels:write` · destructive · Disable a Messaging Hub connector / Вимкнути конектор Messaging Hub (flag messaging_v1)
- `channels_hub_connector_get` · GET `/api/v1/org/messaging/connectors/:id` · `channels:read` · read · A single Messaging Hub connector / Один конектор Messaging Hub (role ≥ manager; flag messaging_v1)
- `channels_hub_connectors_list` · GET `/api/v1/org/messaging/connectors` · `channels:read` · read · List Messaging Hub connectors (SMS, Viber, etc.) / Список конекторів Messaging Hub (SMS, Viber тощо) (role ≥ manager; flag messaging_v1)
- `channels_hub_packages_list` · GET `/api/v1/org/messaging/packages` · `channels:read` · read · Messaging Hub message packages on offer / Пакети повідомлень Messaging Hub, доступні для покупки (role ≥ manager; flag messaging_v1)
- `channels_hub_wallet_get` · GET `/api/v1/org/messaging/wallet` · `channels:read` · read · Message package balance (Messaging Hub wallet) / Баланс пакетів повідомлень (гаманець Messaging Hub) (role ≥ manager; flag messaging_v1)
- `channels_messaging_connect` · PUT `/api/v1/messaging-channels/:id/connect` · `channels:write` · destructive · Connect a Telegram bot to the channel with a BotFather token / Підключити Telegram-бота до каналу за токеном BotFather
- `channels_messaging_create` · POST `/api/v1/messaging-channels` · `channels:write` · write · Create a messaging channel (draft) / Створити канал месенджера (чернетка) (role ≥ owner)
- `channels_messaging_delete` · DELETE `/api/v1/messaging-channels/:id` · `channels:write` · destructive · Delete a messaging channel / Видалити канал месенджера
- `channels_messaging_update` · PATCH `/api/v1/messaging-channels/:id` · `channels:write` · write · Update a messaging channel: agent, status, settings / Оновити канал месенджера: агент, статус, налаштування (role ≥ owner)
- `channels_postcomm_agent_get` · GET `/api/v1/agents/:id/post-communication` · `channels:read` · read · Agent post-communication settings: automatic message and content / Налаштування пост-комунікації агента: автоповідомлення та склад (role ≥ manager)
- `channels_postcomm_agent_save` · PUT `/api/v1/agents/:id/post-communication` · `channels:write` · write · Configure agent post-communication: automatic message and content / Налаштувати пост-комунікацію агента: автоповідомлення та склад (role ≥ owner)
- `channels_postcomm_log_list` · GET `/api/v1/org/post-communication/log` · `channels:read` · read · Post-communication sending journal (newest first) / Журнал надсилань пост-комунікації (новіші першими) (role ≥ manager)
- `channels_postcomm_settings_get` · GET `/api/v1/org/post-communication` · `channels:read` · read · Post-communication: business card, channel order, limit and Telegram/SMS status / Пост-комунікація: візитка, порядок каналів, ліміт і стан Telegram/SMS (role ≥ manager)
- `channels_postcomm_settings_save` · PUT `/api/v1/org/post-communication` · `channels:write` · write · Save the post-communication card, channel order and daily limit / Зберегти візитку, порядок каналів і денний ліміт пост-комунікації (role ≥ owner)
- `channels_telegram_setup_connect` · POST `/api/v1/org/telegram/setup/connect` · `channels:write` · destructive · Connect a Telegram bot with a BotFather token (quick setup) / Підключити Telegram-бота за токеном BotFather (швидке налаштування)
- `channels_telegram_setup_get` · GET `/api/v1/org/telegram/setup` · `channels:read` · read · Telegram bot quick-setup state / Стан швидкого налаштування Telegram-бота (role ≥ owner)
- `channels_telegram_setup_test` · POST `/api/v1/org/telegram/setup/test` · `channels:write` · write · Send a test message from the connected Telegram bot / Надіслати тестове повідомлення від підключеного Telegram-бота (role ≥ owner)

## widget — Website widget / Віджет сайту

- `widget_agent_key_ensure` · POST `/api/v1/org/voice-agents/:id/widget-key` · `widget:write` · write · Ensure a specific voice agent has a widget key / Забезпечити ключ віджета конкретного голосового агента
- `widget_avatar_delete` · DELETE `/api/v1/org/widget-avatar/:slot` · `widget:write` · destructive · Delete a widget avatar slot / Видалити слот аватара віджета
- `widget_avatar_get` · GET `/api/v1/org/widget-avatar` · `widget:read` · read · Widget avatar state: which slots are uploaded / Стан аватара віджета: які слоти завантажено
- `widget_avatar_upload` · POST `/api/v1/org/widget-avatar/:slot` · `widget:write` · write · Upload a widget avatar video/poster slot (base64) / Завантажити відео-/постер-слот аватара віджета (base64) (role ≥ owner)
- `widget_config_get` · GET `/api/v1/org/widget-config` · `widget:read` · read · Website widget appearance config (v1) / Налаштування вигляду віджета сайту (v1)
- `widget_config_update` · PUT `/api/v1/org/widget-config` · `widget:write` · write · Save the website widget appearance config (v1) / Зберегти налаштування вигляду віджета сайту (v1) (role ≥ owner)
- `widget_install_check` · POST `/api/v1/org/widget/install/check` · `widget:write` + `outbound:write` · write · Check whether the widget is installed on the site (the server fetches the page) / Перевірити, чи віджет встановлено на сайті (сервер завантажує сторінку) (role ≥ owner)
- `widget_install_get` · GET `/api/v1/org/widget/install` · `widget:read` · read · Widget embed snippets and the last install check / Код вбудовування віджета та результат останньої перевірки (role ≥ owner)
- `widget_install_site_set` · POST `/api/v1/org/widget/install/site` · `widget:write` + `outbound:write` · write · Save the website address where the widget is installed / Зберегти адресу сайту, де встановлюється віджет (role ≥ owner)
- `widget_key_ensure` · POST `/api/v1/org/widget-key` · `widget:write` · write · Ensure the primary agent has a widget key (create if missing) / Забезпечити ключ віджета основного агента (створити, якщо немає)
- `widget_skins_commit` · POST `/api/v1/org/widget-skins/:id/commit` · `widget:write` · write · Activate a skin after its files are uploaded / Активувати скін після завантаження файлів (role ≥ owner; flag widget_studio_v1)
- `widget_skins_create` · POST `/api/v1/org/widget-skins` · `widget:write` · write · Create a custom widget skin (empty pending asset) / Створити власний скін віджета (порожній ассет у статусі pending) (role ≥ owner; flag widget_studio_v1)
- `widget_skins_delete` · DELETE `/api/v1/org/widget-skins/:id` · `widget:write` · destructive · Delete a custom widget skin / Видалити власний скін віджета (flag widget_studio_v1)
- `widget_skins_list` · GET `/api/v1/org/widget-skins` · `widget:read` · read · List custom widget skins (characters) / Список власних скінів (персонажів) віджета (flag widget_studio_v1)
- `widget_skins_update` · PATCH `/api/v1/org/widget-skins/:id` · `widget:write` · write · Rename a skin or remove some of its states / Перейменувати скін або прибрати його стани (role ≥ owner; flag widget_studio_v1)
- `widget_studio_draft_save` · PUT `/api/v1/org/widget-studio/draft` · `widget:write` · write · Save the Widget Studio draft / Зберегти чернетку студії віджета (role ≥ owner; flag widget_studio_v1)
- `widget_studio_get` · GET `/api/v1/org/widget-studio` · `widget:read` · read · Widget Studio: draft, published version, white-label entitlement / Студія віджета: чернетка, опублікована версія, права на white-label (flag widget_studio_v1)
- `widget_studio_publish` · POST `/api/v1/org/widget-studio/publish` · `widget:write` · write · Publish the Widget Studio draft / Опублікувати чернетку студії віджета (role ≥ owner; flag widget_studio_v1)
- `widget_studio_reset_to_v1` · POST `/api/v1/org/widget-studio/reset-to-v1` · `widget:write` · destructive · Reset Widget Studio back to the simple v1 widget / Скинути студію віджета до простого віджета v1 (flag widget_studio_v1)
- `widget_studio_rollback` · POST `/api/v1/org/widget-studio/rollback` · `widget:write` · destructive · Restore the Widget Studio draft from a published version / Відновити чернетку студії віджета з опублікованої версії (flag widget_studio_v1)
- `widget_studio_versions_list` · GET `/api/v1/org/widget-studio/versions` · `widget:read` · read · Widget Studio published version history / Історія опублікованих версій студії віджета (flag widget_studio_v1)

## telephony — Telephony and numbers / Телефонія та номери

- `telephony_capabilities_get` · GET `/api/v1/org/telephony/capabilities` · `telephony:read` · read · Which telephony features the organization can use (today: whether UniTalk is available) / Які функції телефонії доступні організації (зараз: чи є UniTalk) (role ≥ owner)
- `telephony_connect` · POST `/api/v1/org/telephony/connect` · `telephony:write` · destructive · Connect a telephony provider with an API key / Підключити телефонного провайдера ключем API
- `telephony_dashboard_get` · GET `/api/v1/telephony/dashboard` · `telephony:read` · read · Telephony balance, tariff and billed call history / Баланс телефонії, тариф і історія тарифікованих дзвінків (role ≥ manager)
- `telephony_did_catalog` · GET `/api/v1/org/did/catalog` · `telephony:read` · read · Catalog of DID numbers available to buy / Каталог номерів DID для купівлі (flag did_shop)
- `telephony_did_kyc_submit` · POST `/api/v1/org/did/orders/:id/kyc` · `telephony:write` · write · Confirm an uploaded KYC document for an order / Підтвердити завантажений KYC-документ для замовлення (role ≥ owner; flag did_shop)
- `telephony_did_kyc_upload_intent` · POST `/api/v1/org/did/orders/:id/kyc/upload-intent` · `telephony:write` · write · Get an upload link for a KYC document / Отримати посилання для завантаження KYC-документа (role ≥ owner; flag did_shop)
- `telephony_did_order_cancel` · POST `/api/v1/org/did/orders/:id/cancel` · `telephony:write` · destructive · Cancel a DID number order / Скасувати замовлення номера DID (flag did_shop)
- `telephony_did_order_create` · POST `/api/v1/org/did/orders` · `telephony:write` + `billing:spend` · spend · Place and pay for a DID number order from the wallet / Оформити та оплатити замовлення номера DID з гаманця (flag did_shop)
- `telephony_did_order_get` · GET `/api/v1/org/did/orders/:id` · `telephony:read` · read · A DID number order by id / Замовлення номера DID за id (flag did_shop)
- `telephony_did_orders_list` · GET `/api/v1/org/did/orders` · `telephony:read` · read · List DID number orders / Список замовлень номерів DID
- `telephony_did_reserve` · POST `/api/v1/org/did/reservations` · `telephony:write` + `billing:spend` · spend · Reserve a DID number and get a price quote / Зарезервувати номер DID і отримати цінову пропозицію (flag did_shop)
- `telephony_did_test_call` · POST `/api/v1/org/did/orders/:id/test-call` · `telephony:write` + `billing:spend` · spend · Test call to verify a purchased DID number / Тестовий дзвінок для перевірки придбаного номера DID (flag did_shop)
- `telephony_line_assign` · POST `/api/v1/org/telephony/lines/:id/assign` · `telephony:write` · write · Assign a line to a voice agent (or unassign it) / Призначити лінію голосовому агенту (або зняти призначення) (role ≥ owner)
- `telephony_line_manual_create` · POST `/api/v1/org/telephony/lines/manual` · `telephony:write` + `outbound:write` · write · Add a line of another provider or your own PBX from its SIP data only / Додати лінію іншого провайдера або власної АТС лише за SIP-даними (role ≥ owner)
- `telephony_line_manual_delete` · DELETE `/api/v1/org/telephony/lines/:id` · `telephony:write` · destructive · Delete a line that was added by hand (with its SIP password) / Видалити лінію, додану вручну (разом з її SIP-паролем)
- `telephony_line_provision` · POST `/api/v1/org/telephony/lines/:id/provision` · `telephony:write` · write · Apply or restore the line auto-provisioning at the provider / Застосувати або відкотити автоналаштування лінії у провайдера (role ≥ owner; flag line_provisioning)
- `telephony_line_sip_connect` · PUT `/api/v1/org/telephony/lines/:id/sip` · `telephony:write` + `outbound:write` · write · Connect a line to its agent through a SIP registration (the line's server, login and password) / Підключити лінію до агента через SIP-реєстрацію (сервер, логін, пароль лінії) (role ≥ owner)
- `telephony_line_sip_disconnect` · DELETE `/api/v1/org/telephony/lines/:id/sip` · `telephony:write` · destructive · Disconnect the line's SIP registration (the password is deleted) / Відключити SIP-реєстрацію лінії (пароль видаляється)
- `telephony_line_sip_get` · GET `/api/v1/org/telephony/lines/:id/sip` · `telephony:read` · read · The line's SIP account (without the password) and a prefill for the Connect fields / SIP-обліковий запис лінії (без пароля) і підказка для полів «Підключити» (role ≥ owner)
- `telephony_lines_list` · GET `/api/v1/org/telephony/lines` · `telephony:read` · read · Lines of the connected provider and their agent assignments / Лінії підключеного провайдера та їх призначення агентам (role ≥ owner)
- `telephony_lines_refresh` · POST `/api/v1/org/telephony/lines/refresh` · `telephony:write` · write · Refresh the line list from the provider's cabinet / Оновити список ліній із кабінету провайдера (role ≥ owner)
- `telephony_mobile_connection_assign_number` · POST `/api/v1/org/telephony/mobile-connections/:id/assign-number` · `telephony:write` · write · Retry assigning a HOVORA number to the connection / Ще раз спробувати видати номер HOVORA для підключення (role ≥ owner; flag mobile_connect_v1)
- `telephony_mobile_connection_create` · POST `/api/v1/org/telephony/mobile-connections` · `telephony:write` · write · Connect a mobile number to an agent with an answer mode and working hours / Підключити мобільний номер до агента: режим відповіді, робочі години (role ≥ owner; flag mobile_connect_v1)
- `telephony_mobile_connection_delete` · DELETE `/api/v1/org/telephony/mobile-connections/:id` · `telephony:write` · destructive · Disconnect the mobile number (the HOVORA number will stop answering) / Від'єднати мобільний номер (номер HOVORA перестане відповідати) (flag mobile_connect_v1)
- `telephony_mobile_connection_update` · PATCH `/api/v1/org/telephony/mobile-connections/:id` · `telephony:write` · write · Change the mode, hours or agent, or pause a connection / Змінити режим, години, агента або призупинити підключення (role ≥ owner; flag mobile_connect_v1)
- `telephony_mobile_connections_list` · GET `/api/v1/org/telephony/mobile-connections` · `telephony:read` · read · Mobile number connections to an agent (call forwarding) / Підключення мобільних номерів до агента (переадресація) (role ≥ owner; flag mobile_connect_v1)
- `telephony_numbers_delete` · DELETE `/api/v1/org/phone-numbers/:id` · `telephony:write` · destructive · Remove a phone number from the cabinet / Видалити телефонний номер із кабінету
- `telephony_numbers_list` · GET `/api/v1/org/phone-numbers` · `telephony:read` · read · List the organization's phone numbers and their agents / Список телефонних номерів організації та їх агентів (role ≥ owner)
- `telephony_numbers_update` · PATCH `/api/v1/org/phone-numbers/:id` · `telephony:write` · write · Change a phone number's agent or status / Змінити агента або статус телефонного номера (role ≥ owner)
- `telephony_providers_list` · GET `/api/v1/org/telephony/providers` · `telephony:read` · read · Catalog of supported telephony providers / Каталог підтримуваних телефонних провайдерів (role ≥ owner)
- `telephony_provisioning_status_get` · GET `/api/v1/org/telephony/provisioning/status` · `telephony:read` · read · Line auto-provisioning state without secrets: settings, per-line steps, UniTalk groups, last route request / Стан автоналаштування ліній без секретів: налаштування, кроки read_groups/read_users/… по кожній лінії, групи UniTalk, останній запит маршруту (role ≥ owner)
- `telephony_provisioning_update` · PUT `/api/v1/org/telephony/provisioning` · `telephony:write` · write · Line routing auto-provisioning settings / Налаштування автоналаштування маршрутизації ліній (role ≥ owner)
- `telephony_sip_delete` · DELETE `/api/v1/org/sip` · `telephony:write` · destructive · Disconnect your own SIP trunk / Відключити власний SIP-транк
- `telephony_sip_set` · PUT `/api/v1/org/sip` · `telephony:write` + `outbound:write` · destructive · Connect or update your own SIP trunk / Підключити або оновити власний SIP-транк
- `telephony_test_call` · POST `/api/v1/org/telephony/test-call` · `telephony:write` + `billing:spend` · spend · Test call through the connected provider (paid) / Тестовий дзвінок через підключеного провайдера (платний)
- `telephony_webhook_get` · GET `/api/v1/org/telephony/webhook` · `telephony:read` · read · Provider event webhook setup instructions and health / Інструкція підключення вебхука подій провайдера та його стан (role ≥ owner)

## crm — CRM integrations / CRM-інтеграції

- `crm_connections_list` · GET `/api/v1/org/crm/connections` · `crm:read` · read · The organization's CRM connections: KeyCRM, HubSpot, Pipedrive / Підключення CRM організації: KeyCRM, HubSpot, Pipedrive (role ≥ owner; flag crm_connectors)
- `crm_deliveries_list` · GET `/api/v1/org/crm/deliveries` · `crm:read` · read · CRM lead delivery journal / Журнал передачі лідів у CRM (role ≥ owner; flag crm_connectors)
- `crm_delivery_reconcile` · POST `/api/v1/org/crm/deliveries/:id/reconcile` · `crm:write` · destructive · Resolve a delivery with an unknown outcome: cancel or confirm / Вирішити передачу з невідомим результатом: скасувати або підтвердити (flag crm_connectors)
- `crm_delivery_retry` · POST `/api/v1/org/crm/deliveries/:id/retry` · `crm:write` · write · Retry a failed lead delivery to the CRM / Повторити невдалу передачу ліда в CRM (role ≥ owner; flag crm_connectors)
- `crm_pipelines_list` · GET `/api/v1/org/crm/:provider/pipelines` · `crm:read` · read · CRM pipelines and stages for choosing the mapping / Воронки та етапи CRM для вибору маппінгу (role ≥ owner; flag crm_connectors)
- `crm_preview` · POST `/api/v1/org/crm/:provider/preview` · `crm:read` · read · Preview the CRM lead card for a mapping / Попередній перегляд картки ліда в CRM за маппінгом (role ≥ owner; flag crm_connectors)
- `crm_settings_update` · PUT `/api/v1/org/crm/:provider/settings` · `crm:write` · write · Enable or disable lead delivery to the CRM and set the mapping / Увімкнути/вимкнути передачу лідів у CRM і задати маппінг (role ≥ owner; flag crm_connectors)
- `crm_verify` · POST `/api/v1/org/crm/:provider/verify` · `crm:write` · write · Verify the CRM connection / Перевірити підключення до CRM (role ≥ owner; flag crm_connectors)

## integrations — Other integrations / Інші інтеграції

- `calendar_availability` · GET `/api/v1/calendar/availability` · `integrations:read` · read · Free booking slots / Вільні слоти для запису (role ≥ manager)
- `calendar_calendars_list` · GET `/api/v1/calendar/calendars` · `integrations:read` · read · Calendars of a connected provider (to pick a staff member's calendar) / Календарі підключеного провайдера (для вибору календаря майстра) (role ≥ manager)
- `calendar_settings_get` · GET `/api/v1/calendar/settings` · `integrations:read` · read · Calendar booking settings and the state of all four calendar providers / Налаштування запису в календар і стан усіх чотирьох календарів (role ≥ manager)
- `calendar_settings_update` · PUT `/api/v1/calendar/settings` · `integrations:write` · write · Save the calendar booking settings / Зберегти налаштування запису в календар (role ≥ owner)
- `integrations_apple_calendar_calendars_list` · GET `/api/v1/integrations/apple-calendar/calendars` · `integrations:read` · read · iCloud calendars of the connected Apple ID / Календарі iCloud підключеного Apple ID (role ≥ manager)
- `integrations_apple_calendar_connect` · POST `/api/v1/integrations/apple-calendar/connect` · `integrations:write` · destructive · Connect Apple Calendar (Apple ID + app-specific password) / Підключити Apple Calendar (Apple ID + пароль застосунку)
- `integrations_apple_calendar_disconnect` · POST `/api/v1/integrations/apple-calendar/disconnect` · `integrations:write` · destructive · Disconnect Apple Calendar and wipe the stored password / Відключити Apple Calendar і стерти збережений пароль
- `integrations_apple_calendar_event_create` · POST `/api/v1/integrations/apple-calendar/events` · `integrations:write` · write · Create an event in Apple Calendar / Створити подію в Apple Calendar (role ≥ owner)
- `integrations_apple_calendar_events_list` · GET `/api/v1/integrations/apple-calendar/events` · `integrations:read` · read · Upcoming events of the selected iCloud calendar / Найближчі події обраного календаря iCloud (role ≥ manager)
- `integrations_apple_calendar_select_calendar` · PATCH `/api/v1/integrations/apple-calendar` · `integrations:write` · write · Choose the iCloud calendar used for agent bookings / Обрати календар iCloud для записів агента (role ≥ owner)
- `integrations_apple_calendar_status` · GET `/api/v1/integrations/apple-calendar` · `integrations:read` · read · Apple Calendar (iCloud CalDAV) connection status / Статус підключення Apple Calendar (iCloud CalDAV) (role ≥ manager)
- `integrations_apple_calendar_test` · POST `/api/v1/integrations/apple-calendar/test` · `integrations:read` · read · Re-probe the stored Apple Calendar credentials / Повторно перевірити збережені дані Apple Calendar (role ≥ owner)
- `integrations_caldav_calendars_list` · GET `/api/v1/integrations/caldav/calendars` · `integrations:read` · read · Calendars of the CalDAV account / Календарі CalDAV-акаунта (role ≥ manager)
- `integrations_caldav_connect` · POST `/api/v1/integrations/caldav/connect` · `integrations:write` + `outbound:write` · destructive · Connect a CalDAV calendar (server URL, username, password) / Підключити CalDAV-календар (адреса сервера, логін, пароль)
- `integrations_caldav_disconnect` · POST `/api/v1/integrations/caldav/disconnect` · `integrations:write` · destructive · Disconnect CalDAV and wipe the stored password / Відключити CalDAV і стерти збережений пароль
- `integrations_caldav_select_calendar` · PATCH `/api/v1/integrations/caldav` · `integrations:write` · write · Choose the CalDAV calendar used for agent bookings / Обрати календар CalDAV для записів агента (role ≥ owner)
- `integrations_caldav_status` · GET `/api/v1/integrations/caldav` · `integrations:read` · read · CalDAV connection status (Nextcloud, Fastmail, Yandex...) / Статус підключення CalDAV (Nextcloud, Fastmail, Yandex…) (role ≥ manager)
- `integrations_gateway_delete` · DELETE `/api/v1/org/gateways/:provider` · `integrations:write` · destructive · Delete a notification gateway together with its token / Видалити канал сповіщень разом із токеном
- `integrations_gateway_save` · PUT `/api/v1/org/gateways/:provider` · `integrations:write` + `outbound:write` · destructive · Configure a notification gateway (token, address, SMTP) / Налаштувати канал сповіщень (токен, адреса, SMTP)
- `integrations_gateway_test` · POST `/api/v1/org/gateways/:provider/test` · `integrations:write` · write · Send a test notification through a gateway / Надіслати тестове сповіщення через канал (role ≥ owner)
- `integrations_gateways_list` · GET `/api/v1/org/gateways` · `integrations:read` · read · Notification gateways (Telegram, Viber, WhatsApp, SMS, email) and SIP without secrets / Канали сповіщень організації (Telegram, Viber, WhatsApp, SMS, email) та SIP без секретів (role ≥ manager)
- `integrations_google_calendar_calendars_list` · GET `/api/v1/integrations/google-calendar/calendars` · `integrations:read` · read · Writable calendars of the connected Google account / Календарі підключеного акаунта Google, доступні для запису (role ≥ manager)
- `integrations_google_calendar_disconnect` · POST `/api/v1/integrations/google-calendar/disconnect` · `integrations:write` · destructive · Disconnect Google Calendar and wipe the tokens / Відключити Google Calendar і стерти токени
- `integrations_google_calendar_event_create` · POST `/api/v1/integrations/google-calendar/events` · `integrations:write` · write · Create an event in Google Calendar / Створити подію в Google Calendar (role ≥ owner)
- `integrations_google_calendar_events_list` · GET `/api/v1/integrations/google-calendar/events` · `integrations:read` · read · Upcoming events of the selected Google calendar / Найближчі події обраного календаря Google (role ≥ manager)
- `integrations_google_calendar_oauth_start` · POST `/api/v1/integrations/google-calendar/oauth/start` · `integrations:write` · write · Get the Google OAuth link to connect a calendar (a human opens it) / Отримати посилання Google OAuth для підключення календаря (відкриває людина) (role ≥ owner)
- `integrations_google_calendar_select_calendar` · PATCH `/api/v1/integrations/google-calendar` · `integrations:write` · write · Choose the Google calendar used for agent bookings / Обрати календар Google для бронювань агента (role ≥ owner)
- `integrations_google_calendar_status` · GET `/api/v1/integrations/google-calendar` · `integrations:read` · read · Google Calendar connection status and the selected calendar / Статус підключення Google Calendar і обраний календар (role ≥ manager)
- `integrations_microsoft_calendar_calendars_list` · GET `/api/v1/integrations/microsoft-calendar/calendars` · `integrations:read` · read · Calendars of the connected Microsoft account / Календарі підключеного акаунта Microsoft (role ≥ manager)
- `integrations_microsoft_calendar_disconnect` · POST `/api/v1/integrations/microsoft-calendar/disconnect` · `integrations:write` · destructive · Disconnect Outlook / Microsoft 365 and wipe the tokens / Відключити Outlook / Microsoft 365 і стерти токени
- `integrations_microsoft_calendar_oauth_start` · POST `/api/v1/integrations/microsoft-calendar/oauth/start` · `integrations:write` · write · Get the Microsoft OAuth link to connect a calendar (a human opens it) / Отримати посилання Microsoft OAuth для підключення календаря (відкриває людина) (role ≥ owner)
- `integrations_microsoft_calendar_select_calendar` · PATCH `/api/v1/integrations/microsoft-calendar` · `integrations:write` · write · Choose the Microsoft calendar used for agent bookings / Обрати календар Microsoft для записів агента (role ≥ owner)
- `integrations_microsoft_calendar_status` · GET `/api/v1/integrations/microsoft-calendar` · `integrations:read` · read · Outlook / Microsoft 365 connection status and the selected calendar / Статус підключення Outlook / Microsoft 365 і обраний календар (role ≥ manager)
- `integrations_provider_delete` · DELETE `/api/v1/org/providers/:id` · `integrations:write` · destructive · Disconnect a provider and delete its credentials / Відключити провайдера і видалити його облікові дані
- `integrations_provider_save` · PUT `/api/v1/org/providers/:id` · `integrations:write` + `outbound:write` · destructive · Connect or update a provider (stores credentials) / Підключити або оновити провайдера (збереження облікових даних)
- `integrations_provider_test` · POST `/api/v1/org/providers/:id/test` · `integrations:write` · write · Verify the provider connection with the stored keys / Перевірити підключення провайдера збереженими ключами (role ≥ owner)
- `integrations_providers_catalog` · GET `/api/v1/providers/catalog` · `integrations:read` · read · Catalog of CRM, telephony and e-commerce providers with their credential fields / Каталог провайдерів (CRM, телефонія, e-commerce) і полів їхніх облікових даних
- `integrations_providers_list` · GET `/api/v1/org/providers` · `integrations:read` · read · Providers connected to the organization (no secrets) / Підключені провайдери організації (без секретів) (role ≥ owner)

## org — Organization and settings / Організація та налаштування

- `org_feature_flags_get` · GET `/api/v1/feature-flags` · `org:read` · read · Which feature flags are enabled for the organization / Які функції (feature flags) увімкнені для організації
- `org_growth_minutes_get` · GET `/api/v1/org/growth/minutes` · `org:read` · read · Minutes consumption forecast and when they will run out / Прогноз витрати хвилин і коли вони закінчаться (role ≥ manager)
- `org_growth_moment_get` · GET `/api/v1/org/growth/moment` · `org:read` · read · Contextual growth moment for the cabinet banner / Контекстний «момент зростання» для банера кабінету
- `org_growth_nps_submit` · POST `/api/v1/org/growth/nps` · `org:write` · write · Submit an NPS score (0–10) with an optional comment / Надіслати оцінку NPS (0–10) з коментарем (role ≥ owner)
- `org_growth_referral_create` · POST `/api/v1/org/growth/referral` · `org:write` · write · Issue a referral link through the growth module / Видати реферальне посилання через розділ зростання (role ≥ owner)
- `org_growth_roi_get` · GET `/api/v1/org/growth/roi` · `org:read` · read · ROI: saved customers and savings over 7 or 30 days / ROI: врятовані клієнти та економія за 7 або 30 днів (role ≥ manager)
- `org_journey_get` · GET `/api/v1/org/journey` · `org:read` · read · Organization setup progress (journey): percentages and next steps / Прогрес налаштування організації (journey): відсотки та наступні кроки
- `org_journey_survey_dismiss` · POST `/api/v1/org/journey-survey/dismiss` · `org:write` · write · Dismiss a milestone survey without answering / Закрити опитування віхи без відповіді
- `org_journey_survey_get` · GET `/api/v1/org/journey-survey` · `org:read` · read · Whether the setup-milestone survey (100% / 200%) is due / Чи пора показати опитування на віхах налаштування 100% / 200%
- `org_journey_survey_mark_shown` · POST `/api/v1/org/journey-survey/shown` · `org:write` · write · Mark a milestone survey as shown / Позначити опитування віхи як показане
- `org_journey_survey_submit` · POST `/api/v1/org/journey-survey` · `org:write` · write · Submit the answer to the setup-ease survey / Надіслати відповідь на опитування про зручність налаштування (role ≥ owner)
- `org_me_get` · GET `/api/v1/me` · `org:read` · read · Profile of the user the key acts as, plus a short organization snapshot / Профіль користувача, від імені якого працює ключ, і короткий знімок організації
- `org_notify_prefs_get` · GET `/api/v1/org/notify-prefs` · `org:read` · read · Notification matrix: category → channels, and which channels are connected / Матриця сповіщень: категорія → канали, та які канали підключені
- `org_notify_prefs_update` · PUT `/api/v1/org/notify-prefs` · `org:write` · write · Set which notifications the organization receives and over which channels / Задати, які сповіщення і якими каналами отримує організація (role ≥ owner)
- `org_onboarding_agent_config_get` · GET `/api/v1/onboarding/agent-config` · `org:read` · read · The ready widget agent config and embed snippet / Готовий конфіг агента віджета та код вбудовування
- `org_onboarding_complete` · POST `/api/v1/onboarding/complete` · `org:write` · destructive · Finish onboarding: make the agent live, issue the widget key and trial minutes / Завершити онбординг: зробити агента live, видати widget key і пробні хвилини
- `org_onboarding_delegations_list` · GET `/api/v1/org/onboarding/delegations` · `org:read` · read · Onboarding step delegation links: step, role, e-mail, expiry, used / Посилання-делегації кроків онбордингу: крок, роль, email, строк, використано (role ≥ owner)
- `org_onboarding_domains_set` · PUT `/api/v1/onboarding/domains` · `org:write` · write · Replace the list of domains allowed to mint widget tokens / Замінити список доменів, з яких дозволено видачу токена віджета (role ≥ owner)
- `org_onboarding_events_list` · GET `/api/v1/org/onboarding/events` · `org:read` · read · Latest onboarding journey events / Останні події подорожі онбордингу
- `org_onboarding_get` · GET `/api/v1/onboarding` · `org:read` · read · Widget onboarding wizard state: draft, steps, voice and the ready agent config / Стан майстра онбордингу віджета: чернетка, кроки, голос, готовий конфіг агента
- `org_onboarding_journey_get` · GET `/api/v1/org/onboarding/journey` · `org:read` · read · Customer journey: onboarding steps, score, stage and the next step / Подорож клієнта: кроки онбордингу, бали, етап і наступний крок
- `org_onboarding_step_mark` · POST `/api/v1/org/onboarding/steps/:key` · `org:write` + `outbound:write` · write · Set the state of a journey step (done, skipped, delegated, …) / Позначити стан кроку подорожі (done, skipped, delegated, …) (role ≥ owner)
- `org_onboarding_step_save` · PUT `/api/v1/onboarding/step` · `org:write` · destructive · Save an onboarding wizard step (business name, instructions, voice, domains) / Зберегти крок майстра онбордингу (назва бізнесу, інструкції, голос, домени)
- `org_referral_create` · POST `/api/v1/org/referral` · `org:write` · write · Get or create the organization's referral code / Отримати або створити реферальний код організації (role ≥ owner)
- `org_referral_get` · GET `/api/v1/org/referral` · `org:read` · read · The organization's referral code, share link, rates and statistics / Реферальний код організації, посилання, ставки та статистика (role ≥ owner)
- `org_settings_get` · GET `/api/v1/org/settings` · `org:read` · read · Organization settings: name, time zone, business hours, average check, conversion categories / Налаштування організації: назва, часовий пояс, робочі години, середній чек, конверсійні категорії
- `org_settings_update` · PATCH `/api/v1/org/settings` · `org:write` · write · Change name, time zone, business hours, average check or conversion categories / Змінити назву, часовий пояс, робочі години, середній чек або конверсійні категорії

## billing — Plans and billing / Тарифи та оплата

- `billing_activation_prices_get` · GET `/api/v1/billing/activation-prices` · `billing:read` · read · One-time activation prices for telephony, widget and messaging in UAH at the NBU rate: each on its own (items) and as plan-like bundles (bundles) / Ціни разової активації телефонії, віджета й переписки в грн за курсом НБУ: окремо (items) і пакетом, як у тарифах (bundles)
- `billing_b2b_invoice_create` · POST `/api/v1/billing/b2b-invoices` · `billing:write` · write · Issue a B2B IBAN invoice (JSON + PDF as base64) / Виставити B2B-рахунок на оплату за IBAN (JSON + PDF у base64) (role ≥ owner)
- `billing_checkout_link_create` · POST `/api/v1/checkout-links` · `billing:write` · write · Create a payment link for a plan, a minute pack or a wallet top-up / Створити посилання на оплату тарифу, пакета хвилин або поповнення гаманця (role ≥ owner)
- `billing_entities_list` · GET `/api/v1/billing/entities` · `billing:read` · read · Platform legal entities (FOP3, TOV): requisites, VAT / Юридичні особи платформи (ФОП 3 гр., ТОВ): реквізити, ПДВ
- `billing_entitlements_get` · GET `/api/v1/billing/entitlements` · `billing:read` · read · Plan entitlements: plan, included minutes, packs, wallet in kopiyky / Права за тарифом: план, включені хвилини, пакети, гаманець у копійках (role ≥ manager)
- `billing_entity_get` · GET `/api/v1/org/billing-entity` · `billing:read` · read · The platform legal entity that invoices this organization / Юридична особа платформи, що виставляє рахунки цій організації
- `billing_entity_set` · PUT `/api/v1/org/billing-entity` · `billing:write` · write · Choose whether FOP3 or TOV invoices the organization / Обрати, ФОП 3 гр. чи ТОВ виставляє рахунки організації (role ≥ owner)
- `billing_fx_get` · GET `/api/v1/billing/fx` · `billing:read` · read · Current USD/UAH rate (NBU) used for invoices / Поточний курс USD/UAH (НБУ), що використовується для рахунків (role ≥ manager)
- `billing_intent_get` · GET `/api/v1/billing/intents/:intentId` · `billing:read` · read · State of a payment intent (Stripe/WayForPay) by intentId / Стан наміру оплати (Stripe/WayForPay) за intentId (role ≥ manager)
- `billing_payments_list` · GET `/api/v1/billing/payments` · `billing:read` · read · The organization's payments (WayForPay, Stripe): amount, purpose, activations, status / Оплати організації (WayForPay, Stripe): сума, призначення, активації, стан (role ≥ manager)
- `billing_plan_get` · GET `/api/v1/org/plan` · `billing:read` · read · The organization's selected plan and when it was selected / Обраний план організації та дата вибору
- `billing_plan_set` · PUT `/api/v1/org/plan` · `billing:write` + `billing:spend` · spend · Change the organization's selected commercial plan / Змінити обраний комерційний план організації
- `billing_plans_list` · GET `/api/v1/plans` · `billing:read` · read · Commercial plan catalog: price, setup fee, features / Каталог комерційних планів: ціна, налаштування, можливості
- `billing_stripe_availability_get` · GET `/api/v1/billing/stripe/availability` · `billing:read` · read · Whether Stripe payments are available to the organization: key, mode and flag / Чи доступна організації оплата через Stripe: ключ, режим і прапорець (role ≥ manager)
- `billing_tariffs_list` · GET `/api/v1/tariffs` · `billing:read` · read · Active tariff catalog: plans and minute packs with prices in kopiyky / Активний каталог тарифів: плани та пакети хвилин із цінами в копійках
- `billing_usage_get` · GET `/api/v1/usage` · `billing:read` · read · Usage: minutes, cost, remaining balance, package ratio and low-balance alert / Використання: хвилини, вартість, залишок, відсоток пакета та попередження про низький баланс (role ≥ manager)
- `billing_wallet_ledger_list` · GET `/api/v1/billing/wallet-ledger` · `billing:read` · read · Wallet movement journal (top-ups, charges) with pagination / Журнал рухів гаманця (поповнення, списання) із пагінацією (role ≥ manager)

## support — Support and notifications / Підтримка та сповіщення

- `support_agent_status_get` · GET `/api/v1/support/agent-status` · `support:read` · read · Status of the free text Support Agent / Статус безкоштовного текстового Агента підтримки
- `support_chat_send` · POST `/api/v1/support/chat` · `support:write` · write · Ask HOVORA's free Support Agent (streamed SSE answer) / Запитати у безкоштовного Агента підтримки HOVORA (потокова відповідь SSE) (REST only (binary))
- `support_contacts_get` · GET `/api/v1/support/contacts` · `support:read` · read · HOVORA support contacts (contact channels) / Контакти служби підтримки HOVORA (канали зв'язку)
- `support_notification_mark_read` · PATCH `/api/v1/notifications/:id/read` · `support:write` · write · Mark a notification as read / Позначити сповіщення прочитаним
- `support_notifications_list` · GET `/api/v1/notifications` · `support:read` · read · The latest 50 notifications of the organization (all categories) / Останні 50 сповіщень організації (усі категорії) (role ≥ manager)
- `support_notifications_mark_all_read` · POST `/api/v1/notifications/read-all` · `support:write` · write · Mark every notification of the organization as read / Позначити всі сповіщення організації прочитаними
- `support_notifications_unread_count` · GET `/api/v1/notifications/unread-count` · `support:read` · read · Number of unread notifications / Кількість непрочитаних сповіщень
- `support_org_notification_mark_read` · POST `/api/v1/org/notifications/:id/read` · `support:write` · write · Mark an organization notification as read (idempotent) / Позначити сповіщення організації прочитаним (ідемпотентно)
- `support_org_notifications_list` · GET `/api/v1/org/notifications` · `support:read` · read · Organization notifications filtered by category, unread state and limit / Сповіщення організації з фільтром за категорією, непрочитаними та лімітом (role ≥ manager)
- `support_org_notifications_mark_all_read` · POST `/api/v1/org/notifications/read-all` · `support:write` · write · Mark all organization notifications as read and return the count / Позначити всі сповіщення організації прочитаними та повернути кількість
- `support_ticket_create` · POST `/api/v1/tickets` · `support:write` · write · Open a support ticket (change request, incident, question, refund) / Створити звернення в підтримку (запит змін, інцидент, питання, повернення коштів)
- `support_ticket_update` · PATCH `/api/v1/tickets/:id` · `support:write` · write · Change a ticket's status (open → in_progress → resolved → closed) / Змінити статус звернення (open → in_progress → resolved → closed)
- `support_tickets_list` · GET `/api/v1/tickets` · `support:read` · read · The organization's tickets with status and an SLA-overdue flag / Звернення організації зі статусом і ознакою простроченого SLA

## messages — Messages and events / Надсилання повідомлень і подій

- `messages_calls_list` · GET `/api/v1/public/calls` · `messages:read` · read · Latest organization calls (compact format for external systems) / Останні дзвінки організації (короткий формат для зовнішніх систем) (role ≥ manager)
- `messages_event_record` · POST `/api/v1/public/events` · `messages:write` · write · Record an external system event in the organization's journal (idempotent by externalId) / Записати подію зовнішньої системи в журнал організації (ідемпотентно за externalId)
- `messages_send` · POST `/api/v1/public/messages` · `messages:write` · write · Send a message to the channel configured in the organization (recipient cannot be chosen) / Надіслати повідомлення в канал, налаштований в організації (без вибору одержувача)
