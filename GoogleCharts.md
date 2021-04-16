**для активации необходима добавить модуль _GoogleCharts_**
```php
// ExtraextIndexManagerController
public function loadCustomCssJs()
			{
				$this->addComponent(extraExtManagerController::GoogleChars);
				....
			}
```

Особенности
 - Использует открытую библиотеку [GoogleCharts](https://developers.google.com/chart/interactive/docs?hl=ru)

```js
var a = {
	xtype: extraExt.google.charts.line.xtype,
	layout: 'anchor',
	action: 'chart',
        dateFormat:'YYYYMMDD',
        columns:[],
        data:[],
	url: extraextConnectorUrl,
}
```
добавлены
 - extraExt.google.charts.line.xtype
 - extraExt.google.charts.pie.xtype
 - extraExt.google.charts.area.xtype
 - extraExt.google.charts.annotation.xtype

для работы с процессорами нужно возвращать данные в специальном формате
```php
<?php

	class TestProcessor extends modProcessor
	{

		public function process()
		{
			return $this->outputArray(
				[
					'dateFormat' => 'YYYYMMDD', // Если вы где-то используете Дату укажите здесь ее формат, используется moment.js
					'columns' => [
						'Date' => 'date',
						'Kepler-22b mission' => 'number',
						'Kepler title' => 'string',
						'Kepler text' => 'string',
						'Gliese 163 mission' => 'number',
						'Gliese title' => 'string',
						'Gliese text' => 'string',
					],
					'data' => [
						[20210401, 12400, undefined, undefined,
							10645, undefined, undefined],
						[20210402, 24045, 'Lalibertines', 'First encounter',
							12374, undefined, undefined],
						[20210403, 35022, 'Lalibertines', 'They are very tall',
							15766, 'Gallantors', 'First Encounter'],
						[20210404, 12284, 'Lalibertines', 'Attack on our crew!',
							34334, 'Gallantors', 'Statement of shared principles'],
						[20210405, 8476, 'Lalibertines', 'Heavy casualties',
							66467, 'Gallantors', 'Mysteries revealed'],
						[20210406, 0, 'Lalibertines', 'All crew lost',
							79463, 'Gallantors', 'Omniscience achieved'],
					],
				]
			);
		}

		public function outputArray(array $array, $count = FALSE)
		{
			if ($count === FALSE) {
				$count = count($array);
			}
			$output = json_encode([
				'success' => TRUE,
				'total' => $count,
				'results' => $array,
			]);
			if ($output === FALSE) {
				$this->modx->log(modX::LOG_LEVEL_ERROR, 'Processor failed creating output array due to JSON error ' . json_last_error());
				return json_encode(['success' => FALSE]);
			}
			return $output;
		}
	}

	return 'TestProcessor';
```