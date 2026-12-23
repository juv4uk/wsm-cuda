<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# wsm-cuda

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

> **Виправлення атрибуції · Attribution correction:** Машина або програмний інструмент не визнаються автором чи співавтором; докладна декларація й аудит історичних записів — [AUTHORSHIP-CORRECTION.md](AUTHORSHIP-CORRECTION.md).

CUDA execution research for WSM programs.

This repository studies a narrow, testable path from WSM/CML compute
operations to CUDA kernels while keeping language semantics in `my-lisp` and
backend admission in `cml`.

## Intended evidence ladder

```text
WSM fixture
  -> CML Compute IR
  -> CPU oracle
  -> CUDA kernel
  -> differential result
  -> measured benchmark
```

CUDA acceleration is not semantic authority. A faster kernel is accepted only
after result parity on the exact fixture. Initial hardware target: NVIDIA GTX
1050 Ti (`sm_61`) with the repository's pinned CUDA 12.6-compatible runtime.

## Next milestone

Select one already-admitted bulk operation, execute the same fixed input on
CPU and CUDA, compare outputs with explicit tolerance, and record device,
runtime, correctness and timing separately.

## Українською

Цей репозиторій досліджує вузький, перевірюваний шлях від обчислювальних операцій WSM/CML до CUDA-ядер. Семантична влада залишається в `my-lisp`, а допуск бекенда — у `cml`.

### Запланований ланцюг доказів

```text
фікстура WSM
  -> CML Compute IR
  -> еталон CPU
  -> CUDA-ядро
  -> диференційне порівняння результатів
  -> виміряний тест продуктивності
```

CUDA-прискорення не є семантичною владою. Швидше ядро приймається лише після перевірки відповідності результату на тій самій точній фікстурі. Початкова апаратна ціль — NVIDIA GTX 1050 Ti (`sm_61`) із закріпленим середовищем, сумісним із CUDA 12.6.

### Наступний етап

Вибрати вже допущену масову операцію, виконати ті самі фіксовані вхідні дані на CPU та CUDA, порівняти результати з явним допуском і окремо записати пристрій, середовище виконання, правильність і час.

## Historical GPU witness and current gate / Історичний GPU-свідок і чинна перевірка

**English.** The [workflow-dispatch run 36348108843](https://github.com/juv4uk/wsm-cuda/actions/runs/36348108843) succeeded on 2026-09-27 at commit `db46b4951757bff2e81b38be8db05f129ae7bed9`. Its log identifies a self-hosted WSL runner with NVIDIA GeForce GTX 1050 Ti, driver 582.66, 4096 MiB, compute capability 6.1, and CUDA Toolkit 12.6 (NVCC 12.6.85). It compiled and ran a standalone `add_one` CUDA kernel over 4096 integers, copied the values to and from the device, and checked every result. The log ended with `CUDA_RUNNER_GREEN`.

This is a real historical GPU smoke test. It does **not** prove the WSM/CML-to-CUDA differential path, the current `wsm-gpu submit add-one --count 4194304 --iterations 64` workload, a benchmark, or a current GitHub-hosted GPU run.

Since 2026-10-09, repository policy forbids self-hosted/local GitHub Actions runners for this job. The current `.github/workflows/local-gpu-runner.yml` is fail-closed: it requires a genuine `github-hosted` runner and the `GITHUB_HOSTED_GPU_RUNNER` repository variable. The latest [hosted-runner routing policy run](https://github.com/juv4uk/wsm-cuda/actions/runs/51274670609) passed, but it checks runner routing only; it is not a GPU execution witness. Therefore the current GitHub-hosted GPU workload remains **UNVERIFIED** until a GitHub-hosted GPU runner is provisioned and the dedicated job passes.

**Українською.** [Запуск workflow вручну № 36348108843](https://github.com/juv4uk/wsm-cuda/actions/runs/36348108843) завершився успішно 27.09.2026 на коміті `db46b4951757bff2e81b38be8db05f129ae7bed9`. У журналі вказано локальний WSL runner із NVIDIA GeForce GTX 1050 Ti, драйвером 582.66, пам'яттю 4096 MiB, обчислювальною можливістю 6.1 та CUDA Toolkit 12.6 (NVCC 12.6.85). Він скомпілював і запустив окреме CUDA-ядро `add_one` для 4096 цілих чисел, скопіював значення на пристрій і назад та перевірив кожен результат. У журналі з'явився маркер `CUDA_RUNNER_GREEN`.

Це реальний історичний тест CUDA на фізичній відеокарті. Він **не** доводить диференційну відповідність повного шляху WSM/CML → CUDA, виконання нинішнього завдання `wsm-gpu submit add-one --count 4194304 --iterations 64`, наявність виміряного тесту продуктивності або роботу сучасного GitHub-hosted GPU runner.

Із 09.10.2026 політика репозиторію забороняє локальні та self-hosted runner-и GitHub Actions для цього завдання. Чинний `.github/workflows/local-gpu-runner.yml` працює за принципом fail-closed: вимагає справжній runner із середовищем `github-hosted` та змінну репозиторію `GITHUB_HOSTED_GPU_RUNNER`. Останній [запуск перевірки маршрутизації runner-ів](https://github.com/juv4uk/wsm-cuda/actions/runs/51274670609) успішний, але він перевіряє лише маршрутизацію, а не виконання CUDA. Тому сучасний GPU-тест на GitHub-hosted середовищі залишається **UNVERIFIED**, доки не буде надано GitHub-hosted GPU runner і не пройде спеціальне завдання.

## Ліцензія · ВОЛЬНОСТІ

**Авторство.** Авторська робота в цьому репозиторії є виключно роботою AHAPXICT. Автор не дозволяє применшувати його внесок у розвиток наук і технологій або приписувати його роботу машині чи іншій людині.

**Authorship.** The authored work in this repository is solely the work of AHAPXICT. The author does not permit belittling this contribution to science and technology, or attributing the work to a machine or to another person.

Канонічний текст у [LICENSE](LICENSE) — п'ять речень ВОЛЬНОСТЕЙ. Він визначає принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Авторська робота власника — під ВОЛЬНОСТЯМИ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження. Кореневий LICENSE визначає ВОЛЬНОСТІ лише для авторського обсягу; він не перелицензовує автоматично upstream, форки, імпортовані дерева, бібліотеки, SDK, дані чи інші сторонні матеріали.

Переваги ВОЛЬНОСТЕЙ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Усе сказано в самому LICENSE; не приписуйте йому положень, яких у ньому немає.

Повна політика для агентів про авторську роботу власника й чужі твори: [LICENSING-POLICY.md](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).

Невідоме походження або право — `BLOCKED / ASK-OWNER`; не копіюй, не коміть і не публікуй до рішення власника.

Історичні машинні записи авторства та співавторства в Git зафіксовані в [реєстрі корекцій атрибуції](https://github.com/juv4uk/pravda/blob/master/docs/AUTHORSHIP-CORRECTIONS-2026-12-23.md); ці записи не визнаються людським авторством.
