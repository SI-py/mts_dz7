# ДЗ 7. Локальный инференс

[hw7.ipynb](hw7.ipynb) основан на демо первого семинара. Внутри код, таблицы и разбор результатов. Ссылка на исходный ноутбук указана в первой ячейке.

Модель Qwen3.5-0.8B: Q4_K_M на GPU и CPU, Q8_0 на GPU для бонуса. Короткий и длинный вход, выход 128/512 токенов, 1/2/3 параллельных запроса. В каждой точке три повтора, температура 0. Кеш проверяется отдельной серией.

- [Таблица](results/table.md): средние, медианы, перцентили, память и условия запуска.
- `results/summary.csv`: сводные числа.
- `results/raw_runs.jsonl`: исходные запросы, ответы, времена прихода чанков и метрики.
- `results/batches.jsonl`: группы запросов, throughput и отсчёты RSS.
- `results/environment.json`, `command_*.json`, `server_*.log`: версии, железо, команды и логи.

## Открыть ноутбук

Нужен Python 3.11+. Из папки с `hw7.ipynb`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name hw7 --display-name "Python (hw7)"
python -m jupyterlab hw7.ipynb
```

Выберите ядро `Python (hw7)` и выполните все ячейки. При `RUN_BENCHMARK = False` таблица пересобирается из сохранённых данных, модель не запускается.

## Повторить замеры

Для новых замеров нужны macOS на Apple Silicon и около 2 ГБ под веса и движок:

```bash
mkdir -p tools models
curl -fL --retry 3 https://github.com/ggml-org/llama.cpp/releases/download/b13030/llama-b13030-bin-macos-arm64.tar.gz -o tools/llama.tar.gz
tar -xzf tools/llama.tar.gz -C tools
curl -fL --retry 3 https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/resolve/6ab461498e2023f6e3c1baea90a8f0fe38ab64d0/Qwen3.5-0.8B-Q4_K_M.gguf -o models/Qwen3.5-0.8B-Q4_K_M.gguf
curl -fL --retry 3 https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/resolve/6ab461498e2023f6e3c1baea90a8f0fe38ab64d0/Qwen3.5-0.8B-Q8_0.gguf -o models/Qwen3.5-0.8B-Q8_0.gguf
```

В ячейке параметров поставьте `RUN_BENCHMARK = True` и `RESULTS = HERE / "results_new"`. Выполните ноутбук целиком. Старые замеры останутся в `results/`.

Прогрев не входит в статистику. В основной сетке кеш промпта выключен. Метрики снимаются на клиенте: ток/с включает обработку входа, TPOT считается по формуле из демо. RSS относится к процессу сервера; всю память Metal он не учитывает.
