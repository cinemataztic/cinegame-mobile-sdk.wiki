The Timer Component can be used as a stop clock. You can use it for countdowns and countups. When the time has passed, OnTimeout event will be invoked.

OnUpdate will output the normalized time eg for Image.fillAmount or Slider.normalizedValue.

OnUpdateString will format the TimeSpan value for eg a Text, TextMesh or TMPro.Text component.

You can invoke methods StartClock, StopClock and ResumeClock as you please-- eg if you need some method for pausing the timer, you can invoke the StopClock method and then later call ResumeClock to continue the game.
