{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "3cfaf7ce",
   "metadata": {},
   "outputs": [],
   "source": [
    "from deep_translator import GoogleTranslator\n",
    "text=\"سلام خوبی\"\n",
    "en=GoogleTranslator(source=\"auto\",target=\"en\").translate(text)\n",
    "print(\"text:\",text)\n",
    "print(\"EN:\",en)"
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
