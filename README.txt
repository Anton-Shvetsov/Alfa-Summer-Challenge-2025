Основной блокнот - alfa-summer-challenge-catboost-500-v5 - обучение ансамбля моделей CatBoostRegressor 
	в режиме стратифицированной кросс-валидации. 

Блокноты в директории feature_engineering служат различным методам формирования признаков:
	- feature-engineering-handmade-0, feature-engineering-handmade-1, feature-engineering-handmade-2 - 
	  различные аггрегации по времени и mcc кодам (признаки из данных блокнотов могут дублироваться);
	- feature-engineering-coles - генерация эмбеддингов клиентов с помощью Contrastive Learning for Event Sequences;
	- feature-engineering-tsfresh - автоматическое извлечение и отбор признаков из временных рядов.

Блокнот feature-concatenation - объединение признаков, полученных с помощью блокнотов в папке feature_engineering.

Блокнот feature_selection - отбор признаков с помощью catboost по целевой метрике.

В директории models сохранен лучший ансамбль моделей.

- Обучение всех моделей происходило в среде kaggle с использованием GPU P100.

- Пути во всех файлах указаны для среды kaggle.