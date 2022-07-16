from email.mime import audio
from playsound import playsound
from gtts import gTTS
import speech_recognition as sr 
import os
import time
from datetime import datetime
import random
import webbrowser
from selenium import webdriver



r = sr.Recognizer()



def record(ask = False):
    with sr.Microphone() as source:
        if ask:
            print(ask)
        audio = r.listen(source)
        voice = ""
        try:
            voice = r.recognize_google(audio, language="tr-TR")
        except sr.UnknownValueError:
            print("Asistan: anlayamadım")
        except sr.RequestError:
            print("Asistan: sistem çalışmıyor")
        return voice





def response(voice):
    if "merhaba" in voice:
        speak("sanada merhaba")

    if "mari" in voice:
        speak("efendim")

    if "selam" in voice:
        speak("sanada selam")

    if "teşekkür ederim" in voice or "teşekkürler" in voice:
        speak("rica ederim")

    if "tamamdır" in voice:
        speak("görüşürüz")
        exit()

    if "jarvis" in voice:
        speak("Efendim")

    if "hangi gündeyiz" in voice:
        today = time.strftime("%A")
        today.capitalize()
        if today == "Monday":
            today = "Pazartesi"

        elif today == "Tuesday":
            today = "Salı"

        elif today == "Wednesday":
            today = "Çarşamba"

        elif today == "Thursday":
            today = "Perşembe"

        elif today == "Friday":
            today = "Cuma"

        elif today == "Saturday":
            today = "Cumartesi"

        elif today == "Sunday":
            today = "Pazar"

        speak(today)
    
    if "saat kaç" in voice:
        selection = ["Saat şu an: ", "Hemen bakıyorum: "]
        clock = datetime.now().strftime("%H:%M")
        selection = random.choice(selection)
        speak(selection + clock)

    if "google'da ara" in voice:
        speak("Ne aramamı istiyorsun?")
        search = record()
        url = "https://www.google.com/search?q={}".format(search)
        webbrowser.get().open(url)
        speak("{} için Google'da bulabildiklerimi listeliyorum.".format(search))
    
    
    if "film aç" in voice:
      try:
          speak("Hangi filmi açmamı istersiniz")
          search=record()
          speak("{} filmini açıyorum....".format(search))

          url="https://www.google.com/search?q={}+izle".format(search)

          tarayici=webbrowser.Chrome()
          webbrowser.get().open(url)

          buton=tarayici.find_element_by_xpath("//*[@id='rso']/div[2]/div/div[1]/div/a/h3")
          buton.click()
      except:
          speak("Filminiz Hazır")
    


    if "video aç" in voice or "müzik aç" in voice or "youtube aç" in voice:
      try:
          speak("Ne açmamı istersiniz")
          search=record()
          speak("{} açıyorum....".format(search))

          url="https://www.youtube.com/results?search_query={}".format(search)

          tarayici=webbrowser.Chrome()
          webbrowser.get().open(url)

          buton=tarayici.find_element_by_xpath("//*[@id='video-title']/yt-formatted-string")
          buton.click()
      except:
          speak("tamamdır")
    
    



def speak(string):
    tts = gTTS(text=string, lang="tr", slow=False)
    file = "answer.mp3"
    tts.save(file)
    playsound(file)
    os.remove(file)





speak("Selam")
while True:
    voice = record()
    if voice != '':
        voice = voice.lower()
        print(voice.capitalize())
    response(voice)




