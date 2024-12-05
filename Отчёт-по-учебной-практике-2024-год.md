Welcome to the Client-Server RSA wiki!
1. Техническое задание: [ТЗ.docx](https://github.com/user-attachments/files/18022127/default.docx)

2. Спецификация: [Спецификация.docx](https://github.com/user-attachments/files/18022134/default.docx)

3. Функциональные требования: 
     * 	вход в систему;
     * 	обмен обычными сообщениями (входными данными являются любые символы UTF-16);
     * 	выбор метода шифрования
     * 	генерация и раздача ключей шифрования и дешифрования;
     * 	обмен шифрованными данными;
     * 	приложение должно предоставить показ дешифрованного сообщения на стороне сервера чтоб сверить с сообщением до шифрования и убедиться в правильности работы модулей шифрования и дешифрования;
4. Нефункциональные требования: 

     * 	Требования к надежности: надежность системы в целом зависит от надежности используемой операционной системы. Серверная часть должна обслуживать без сбоев одновременное подключение и работу для одного индивидуального клиента к серверу. Обе части должны без потерь передавать информацию по каналу связи между клиентом и сервером.
     * 	Условия эксплуатации - стандартные условия эксплуатации программных продуктов. Для дальнейшей эксплуатации нужен один пользователь.
     * 	Требования к составу и параметрам технических средств: Для нормальной работы как серверной, так и клиентской частей необходимо:
>        а)  Компьютер с процессором не ниже Intel Pentium-100 или 100%- совместимым;
>        б)  Оперативная память не менее 1Gb;
>        в)  Жесткий диск или SSD объемом не менее 1 Gb;
>        г)  Настроенный протокол TCP/IP.

5. Диаграмма вариантов использования: 
![MOd2O0Hawa4](https://github.com/user-attachments/assets/00fd9d5b-c108-48e3-a049-f32d22179814)

6. Диаграмма классов:
![rg_SgPR-va4](https://github.com/user-attachments/assets/9552cbce-2800-4fc9-977f-bcff0005bf5c)

7. Макет приложения:
![image](https://github.com/user-attachments/assets/0bbcf6db-4e10-4b34-b407-e6f96cca072c)
![image](https://github.com/user-attachments/assets/d37f61f9-07af-4227-b200-b1373e3d2830)

8. Код:
![image](https://github.com/user-attachments/assets/a7d2d966-c730-4d1a-bad0-06c89097829b)

9. Диаграмма последовательностей:

![dJexcVa9cYw](https://github.com/user-attachments/assets/52ee6110-d6f2-46dd-9f6c-363880bd6d6b)

10. Тестовый граф, тестовые пути и результаты тест-кейсов:
*  Тестовый граф:

![Tb1T2H7tFOk](https://github.com/user-attachments/assets/4b15cd71-cb07-4775-958e-1b9ba14a673a)
> 1. Открытие программы;
> 2. Запуск и работа сервера;
> 3. Запуск и работа клиента, подключение к серверу;
> 4. Возникновение ошибки если клиент запущен без запуска сервера;
> 5. Закрытие программы

*  Тестовые пути:
> * Т1: 1-3-4-5;
> * Т2: 1-2-3-2-5;
> * Т3: 1-2-3-5;

1. 	Т1: открытие программы - запуск и работа клиента, подключение к серверу - возникновение ошибки если 
        клиент запущен без запуска сервера - закрытие программы;
2. 	Т2: открытие программы - запуск и работа сервера - запуск и работа клиента, подключение к серверу - 
        запуск и работа сервера - закрытие программы; 
3.  Т3: открытие программы - запуск и работа сервера - запуск и работа клиента, подключение к серверу - 
        закрытие программы;
*  Тест-кейсы:

![xWpnB0amVxA](https://github.com/user-attachments/assets/f0c1a1b5-3634-4201-a6f5-163f0869b7f1)
![DncR6X_-0Kc](https://github.com/user-attachments/assets/de871676-b4b8-4b94-bfb1-f092365d0f56)
![K7weXcpFvdg](https://github.com/user-attachments/assets/05363043-9444-4b1b-9a30-7de027e2f4f7)
![VlHk3gpwoPY](https://github.com/user-attachments/assets/2e380a51-4b33-45b0-bec5-d8b73acf6eaf)
![FquhR93Wefk](https://github.com/user-attachments/assets/c7364942-1fe9-40ec-9b94-44eeb71d2057)
![Hk2rbhVDH6g](https://github.com/user-attachments/assets/8ab11faf-fd86-48d5-a829-e742ad8c3c8f)
![H3-WLwb-xuM](https://github.com/user-attachments/assets/5932db36-3806-4ced-a0b6-b75e160e281d)
![iThWmsP98K4](https://github.com/user-attachments/assets/e8bec654-f4ac-4d78-ad6c-75d8dca7a18c)
![VSllqtabmOg](https://github.com/user-attachments/assets/562c727b-1a78-4e46-a980-c53455a98707)
![s4NQA9Q-Ymk](https://github.com/user-attachments/assets/b9b8c046-aa1c-4b85-9c78-ed3a66ef98bd)
![B8avVP0NUqo](https://github.com/user-attachments/assets/619f850f-9fee-4329-8e15-927031d2ad98)
![WDit9XZzq7U](https://github.com/user-attachments/assets/61f7e6e2-7833-4191-bce5-508869ac50be)
![Y5O2xEC0pMA](https://github.com/user-attachments/assets/5fe76fe4-4f07-40c1-96a0-6fd52490d9b8)

11. Руководство пользователя:














