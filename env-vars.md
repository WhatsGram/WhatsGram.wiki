## Environment Variables used in WhatsGram

- <a href="#tg_bot_token-required"> TG_BOT_TOKEN </a>
- <a href="#tg_owner_id-required"> TG_OWNER_ID </a>
- <a href="#remove_bg_api-optional"> REMOVE_BG_API </a>
- <a href="#db_url-required"> DB_URL </a>
- <a href="#pmguard_enabled-optional"> PMGUARD_ENABLED </a>
- <a href="#pmguard_action-optional"> PMGUARD_ACTION </a>
- <a href="#ocr_space_api_key-optional"> OCR_SPACE_API_KEY </a>
- <a href="#deta_project_key-required"> DETA_PROJECT_KEY </a>

---------------

### TG_BOT_TOKEN (Required):
    Telegram Bot token. Get it from https://telegram.dog/BotFather

### TG_OWNER_ID (Required):
    Telegram user ID of the owner.

### REMOVE_BG_API (Optional):
    API key for https://remove.bg

### DB_URL (Required):
    MongoDB connection string. Get it from https://www.mongodb.com/

### PMGUARD_ENABLED (Optional):
    A boolean value indicating whether PM Guard is enabled or not.
    true - Enabled,  false - Disabled,  Default: false

### PMGUARD_ACTION (Optional):
    Defaullt action to be taken when user reaches to max warning limit.
    Values = block or mute  |  default = mute

### OCR_SPACE_API_KEY (Optional):
    API key for processing OCR. Get it from https://ocr.space/ocrapi

### DETA_PROJECT_KEY (Required):
    API key for performing session backup via DETA. Get it from https://www.deta.sh/