import os
import queue
import threading
import time
from telegram import Update
from telegram.ext import Updater, CommandHandler, MessageHandler, filters, CallbackContext

TOKEN = "8378165681:AAFxZ_0CxrsP-yEoLRsoLBlCuqNl2Uwadt4"
MAX_FILE_SIZE = 2 * 1024 * 1024 * 1024  # 2GB
QUEUE_LIMIT = 100
PROCESSING_INTERVAL = 4  # ثانیه

file_queue = queue.Queue(maxsize=QUEUE_LIMIT)
processing_lock = threading.Lock()

def start(update: Update, context: CallbackContext):
    update.message.reply_text(
        "سلام! من ربات تغییر نام فایل‌ها هستم.\n"
        f"- حداکثر حجم فایل: 2GB\n"
        f"- حداکثر فایل در صف: {QUEUE_LIMIT}\n"
        "- تمام فایل‌های ارسالی (نه فقط فوروارد شده) را پردازش می‌کنم."
    )

def queue_status(update: Update, context: CallbackContext):
    status = (
        f"وضعیت صف پردازش:\n"
        f"- فایل‌های در صف: {file_queue.qsize()}\n"
        f"- ظرفیت باقیمانده: {QUEUE_LIMIT - file_queue.qsize()}\n"
        f"- زمان تقریبی پردازش: {file_queue.qsize() * PROCESSING_INTERVAL} ثانیه"
    )
    update.message.reply_text(status)

def process_queue():
    while True:
        if not file_queue.empty():
            with processing_lock:
                try:
                    item = file_queue.get()
                    update, context, file_type, file_id, file_name = item
                    
                    process_file(update, context, file_type, file_id, file_name)
                    
                    file_queue.task_done()
                except Exception as e:
                    print(f"Error processing file: {e}")
        
        time.sleep(PROCESSING_INTERVAL)

def process_file(update: Update, context: CallbackContext, file_type: str, file_id: str, original_name: str):
    try:
        bot = context.bot
        ext = os.path.splitext(original_name)[1] if original_name else ""
        new_name = f"uploaded file{ext}"
        
        # دانلود فایل
        file = bot.get_file(file_id)
        file.download(custom_path=new_name)
        
        # آپلود مجدد با نام جدید
        with open(new_name, 'rb') as f:
            if file_type == 'document':
                update.message.reply_document(document=f, filename=new_name)
            elif file_type == 'photo':
                update.message.reply_photo(photo=f)
            elif file_type == 'video':
                update.message.reply_video(video=f, filename=new_name)
            elif file_type == 'audio':
                update.message.reply_audio(audio=f, filename=new_name)
            elif file_type == 'voice':
                update.message.reply_voice(voice=f)
            elif file_type == 'sticker':
                update.message.reply_sticker(sticker=f)
        
        # حذف فایل موقت
        os.remove(new_name)
        
    except Exception as e:
        update.message.reply_text(f"خطا در پردازش فایل: {str(e)}")

def handle_message(update: Update, context: CallbackContext):
    message = update.message
    
    try:
        file_info = None
        file_type = None
        
        if message.document:
            if message.document.file_size > MAX_FILE_SIZE:
                update.message.reply_text("حجم فایل بیش از 2GB است!")
                return
            file_info = message.document
            file_type = 'document'
        
        elif message.photo:
            file_info = message.photo[-1]  # بزرگترین سایز
            if file_info.file_size > MAX_FILE_SIZE:
                update.message.reply_text("حجم عکس بیش از 2GB است!")
                return
            file_type = 'photo'
        
        elif message.video:
            if message.video.file_size > MAX_FILE_SIZE:
                update.message.reply_text("حجم ویدیو بیش از 2GB است!")
                return
            file_info = message.video
            file_type = 'video'
        
        elif message.audio:
            if message.audio.file_size > MAX_FILE_SIZE:
                update.message.reply_text("حجم فایل صوتی بیش از 2GB است!")
                return
            file_info = message.audio
            file_type = 'audio'
        
        elif message.voice:
            if message.voice.file_size > MAX_FILE_SIZE:
                update.message.reply_text("حجم پیام صوتی بیش از 2GB است!")
                return
            file_info = message.voice
            file_type = 'voice'
        
        elif message.sticker:
            file_info = message.sticker
            file_type = 'sticker'
        
        if file_info and file_type:
            if file_queue.full():
                update.message.reply_text(f"صف پردازش پر است! (حداکثر {QUEUE_LIMIT} فایل)")
                return
            
            file_queue.put((
                update,
                context,
                file_type,
                file_info.file_id,
                getattr(file_info, 'file_name', None)
            ))
            
            position = file_queue.qsize()
            update.message.reply_text(
                f"فایل به صف پردازش اضافه شد.\n"
                f"موقعیت در صف: {position}\n"
                f"زمان تقریبی پردازش: {position * PROCESSING_INTERVAL} ثانیه"
            )
        else:
            # اگر پیام حاوی فایل نبود، متن آن را بدون تغییر ارسال می‌کنیم
            if message.text:
                update.message.reply_text(message.text)
    
    except Exception as e:
        update.message.reply_text(f"خطا در پردازش درخواست: {str(e)}")

def main():
    updater = Updater(TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CommandHandler("status", queue_status))
    dp.add_handler(MessageHandler(filters.all & ~filters.command, handle_message))

    threading.Thread(target=process_queue, daemon=True).start()

    updater.start_polling()
    updater.idle()

if __name__ == '__main__':
    main()
