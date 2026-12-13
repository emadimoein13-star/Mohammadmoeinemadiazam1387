{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "254ccac0",
   "metadata": {},
   "outputs": [],
   "source": [
    "import logging\n",
    "from telegram import Update\n",
    "from telegram.ext import ApplicationBuilder, ContextTypes, CommandHandler, MessageHandler, filters \n",
    "import time\n",
    "\n",
    "logging.basicConfig( format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO\n",
    "\n",
    ")\n",
    "\n",
    "async def start(update: Update, context: ContextTypes.DEFAULT_TYPE): await context.bot.send_message(chat_id=update.effective_chat.id, text=\"I'm bot, please talk to me !\")\n",
    "\n",
    "async def test(update: Update, context: ContextTypes.DEFAULT_TYPE):\n",
    "\n",
    "\n",
    "    await update.message.reply_text(\"salam\")\n",
    "    \n",
    "    \n",
    "async def robot1(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:\n",
    "    text=update.message.text\n",
    "    print(text)\n",
    "    \n",
    "    if text=='how are you':\n",
    "        \n",
    "    \n",
    "        await update.message.reply_text(\"i m good and how are you?\")\n",
    "        \n",
    "        \n",
    "        if text=='saat':\n",
    "            t=time.time()\n",
    "            realtime=time.ctime(t)\n",
    "            await update.message.reply_text(realtime)\n",
    "        \n",
    "        \n",
    "\n",
    "\n",
    "async def image(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:\n",
    "\n",
    "    await update.message.reply_text(\"you photo\")\n",
    "\n",
    "\n",
    "\n",
    "\n",
    "if __name__=='__main':\n",
    "    application=ApplicationBuilder().token('').build()\n",
    "    start_handler = CommandHandler('start', start)\n",
    "    application.add_handler(start_handler)\n",
    "    start_handler = CommandHandler('test', test)\n",
    "    application.add_handler(start_handler)\n",
    "    \n",
    "    new_h=MessageHandler(filters=filters.TEXT ,callback= robot1)\n",
    "    application.add_handler(new_h)\n",
    "    \n",
    "    application.run_polling()"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.8.8"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
