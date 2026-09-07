import csv
import os
from datetime import datetime

from telegram import (
    Update,
    ReplyKeyboardMarkup,
    ReplyKeyboardRemove,
    KeyboardButton,
)
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ConversationHandler,
    ContextTypes,
    filters,
)

# ============ SOZLAMALAR (shu yerni to'ldiring) ============
BOT_TOKEN = "8235114226:AAHq0XhNkRYS5WFSqJYUZqn1U44pTbMxFJc"   # @BEOlimpiada2026_bot tokeni
ADMIN_CHAT_ID = 810514719          # Mirshod (admin) Telegram ID raqami
CSV_FILE = "royxatdan_otganlar.csv"

# Fanlar ro'yxatini o'zingizga moslang (har qatorda 2 tadan tugma bo'ladi)
FANLAR = [
    ["Matematika", "Fizika"],
    ["Kimyo", "Biologiya"],
    ["Ingliz tili", "Ona tili"],
    ["Tarix", "Boshqa"],
]
# =============================================================

FISH, FAN, TELEFON = range(3)


def ensure_csv():
    if not os.path.exists(CSV_FILE):
        with open(CSV_FILE, "w", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerow(
                ["Sana", "Ism Familiya Sharifi", "Fan", "Telefon raqami", "Username", "Telegram ID"]
            )


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Assalomu alaykum! BOOK EDUCATION olimpiadasiga xush kelibsiz.\n\n"
        "Ro'yxatdan o'tish uchun to'liq Ism Familiya Sharifingizni kiriting:",
        reply_markup=ReplyKeyboardRemove(),
    )
    return FISH


async def get_fish(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data["fish"] = update.message.text
    keyboard = ReplyKeyboardMarkup(FANLAR, resize_keyboard=True, one_time_keyboard=True)
    await update.message.reply_text("Qaysi fandan qatnashmoqchisiz?", reply_markup=keyboard)
    return FAN


async def get_fan(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data["fan"] = update.message.text
    contact_button = KeyboardButton("📱 Raqamimni yuborish", request_contact=True)
    keyboard = ReplyKeyboardMarkup([[contact_button]], resize_keyboard=True, one_time_keyboard=True)
    await update.message.reply_text(
        "Telefon raqamingizni tugma orqali yuboring yoki qo'lda kiriting "
        "(masalan: +998901234567):",
        reply_markup=keyboard,
    )
    return TELEFON


async def get_telefon(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.contact:
        telefon = update.message.contact.phone_number
    else:
        telefon = update.message.text

    fish = context.user_data.get("fish")
    fan = context.user_data.get("fan")
    user = update.effective_user

    ensure_csv()
    with open(CSV_FILE, "a", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(
            [
                datetime.now().strftime("%Y-%m-%d %H:%M"),
                fish,
                fan,
                telefon,
                f"@{user.username}" if user.username else "-",
                user.id,
            ]
        )

    await update.message.reply_text(
        "Rahmat! Siz muvaffaqiyatli ro'yxatdan o'tdingiz. ✅\nTez orada siz bilan bog'lanamiz.",
        reply_markup=ReplyKeyboardRemove(),
    )

    if ADMIN_CHAT_ID:
        await context.bot.send_message(
            chat_id=ADMIN_CHAT_ID,
            text=(
                "🆕 Yangi ro'yxatdan o'tish!\n\n"
                f"👤 F.I.Sh: {fish}\n"
                f"📚 Fan: {fan}\n"
                f"📞 Telefon: {telefon}\n"
                f"🔗 Username: @{user.username if user.username else '-'}"
            ),
        )

    return ConversationHandler.END


async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Ro'yxatdan o'tish bekor qilindi. Qaytadan boshlash uchun /start bosing.",
        reply_markup=ReplyKeyboardRemove(),
    )
    return ConversationHandler.END


async def royxat(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Faqat admin uchun: to'liq ro'yxat faylini yuboradi."""
    if update.effective_user.id != ADMIN_CHAT_ID:
        return
    ensure_csv()
    await update.message.reply_document(document=open(CSV_FILE, "rb"))


def main():
    ensure_csv()
    app = Application.builder().token(BOT_TOKEN).build()

    conv_handler = ConversationHandler(
        entry_points=[CommandHandler("start", start)],
        states={
            FISH: [MessageHandler(filters.TEXT & ~filters.COMMAND, get_fish)],
            FAN: [MessageHandler(filters.TEXT & ~filters.COMMAND, get_fan)],
            TELEFON: [
                MessageHandler((filters.TEXT | filters.CONTACT) & ~filters.COMMAND, get_telefon)
            ],
        },
        fallbacks=[CommandHandler("cancel", cancel)],
    )

    app.add_handler(conv_handler)
    app.add_handler(CommandHandler("royxat", royxat))

    print("Bot ishga tushdi...")
    app.run_polling()


if __name__ == "__main__":
    main()
