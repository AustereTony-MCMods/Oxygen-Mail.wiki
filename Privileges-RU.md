# Привилегии Oxygen: Mail

Общие сведения о системе привилегий: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System)

Привилегии, добавляемые Mail:

 - "mail:mailboxSize" [id - 800, type - INT] - определяет размер почтового ящика
 - "mail:allowMailSending" [id - 801, type - INT] - возможность отправлять почту. По умолчанию любой игрок может отправлять почту.
 - "mail:mailSendingCooldownSeconds" [id - 802, type - INT] - кулдаун отправки почты
 
 - "mail:remittanceMaxValue" [id - 820, type - LONG] - максимальная сумма денежного перевода
 - "mail:packageMaxAmount" [id - 821, type - INT] - максимальное количество предметов в посылке
 - "mail:packageWithCODMaxValue" [id - 822, type - LONG] - максимальная сумма для посылки наложенным платежом
 
 - "mail:letterPostageValue" [id - 830, type - INT] - денежный сбор за отправку письма
 - "mail:remittancePostagePercent" [id - 831, type - INT] - денежный сбор за отправку денежного перевода (процент от суммы перевода)
 - "mail:packagePostageValue" [id - 832, type - LONG] - денежный сбор за отправку посылки
 - "mail:packageWithCODPostagePercent" [id - 833, type - INT] - комиссия за продажу предмета наложенным платежом (процент от стоимости)
 
Значения привилегий переопределяют соответствующие параметры конфигурации.