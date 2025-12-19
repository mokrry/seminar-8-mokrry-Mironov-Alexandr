# Решение задач по хранимым процедурам и функциям

## Задания

### Задание 1. Создание хранимой процедуры.

**Цель:** процедура добавляет новую должность в таблицу `JOBS`. Максимальная зарплата для новой должности устанавливается как удвоенная минимальная зарплата.

a. Создайте хранимую процедуру с именем `NEW_JOB`, которая принимает три параметра:
- Идентификатор должности (`job_id`),
- Название должности (`job_title`),
- Минимальную зарплату (`min_salary`).

Ответ:
```sql
CREATE OR REPLACE PROCEDURE new_job(
    p_job_id     varchar,
    p_job_title  varchar,
    p_min_salary integer
)
    LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO jobs(job_id, job_title, min_salary, max_salary)
    VALUES (p_job_id, p_job_title, p_min_salary, p_min_salary * 2);
END;
$$;
```

b. Выполните процедуру, добавив должность со следующими параметрами:
- `job_id`: `'SY_ANAL'`
- `job_title`: `'System Analyst'`
- `min_salary`: `6000`

Ответ:
```sql
CALL new_job('SY_ANAL', 'System Analyst', 6000);
```

---

### Задание 2. Создание хранимой процедуры.

**Цель:** Добавить запись в историю изменения должности сотрудника и обновить данные сотрудника.

a. Создайте процедуру с именем `ADD_JOB_HIST`, которая принимает два параметра:
- Идентификатор сотрудника (`employee_id`),
- Новый идентификатор должности (`job_id`).

Процедура должна:
- Добавить новую запись в `JOB_HISTORY` с текущей датой найма сотрудника в качестве даты начала и сегодняшней датой в качестве даты окончания.
- Обновить дату найма сотрудника в таблице `EMPLOYEES` на сегодняшнюю дату.
- Изменить должность сотрудника на новую и установить его зарплату как минимальная зарплата этой должности плюс 500.
- Добавить обработку исключений на случай, если сотрудник не существует.

Ответ:
```sql
CREATE OR REPLACE PROCEDURE add_job_hist(
    p_employee_id integer,
    p_new_job_id  varchar
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_old_hire_date date;
    v_old_job_id    varchar(10);
    v_dept_id       integer;
    v_new_min_sal   integer;
BEGIN
    -- 1) получаем сотрудника (STRICT, чтобы если нет строки — было NO_DATA_FOUND)
    BEGIN
        SELECT hire_date, job_id, department_id
        INTO STRICT v_old_hire_date, v_old_job_id, v_dept_id
        FROM employees
        WHERE employee_id = p_employee_id;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE EXCEPTION 'Сотрудник с employee_id=% не найден', p_employee_id;
    END;

    -- 2) получаем минимальную зп новой должности
    BEGIN
        SELECT min_salary
        INTO STRICT v_new_min_sal
        FROM jobs
        WHERE job_id = p_new_job_id;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE EXCEPTION 'Должность с job_id=% не найдена', p_new_job_id;
    END;

    -- 3) пишем историю (фиксируем старую должность сотрудника)
    INSERT INTO job_history(employee_id, start_date, end_date, job_id, department_id)
    VALUES (p_employee_id, v_old_hire_date, current_date, v_old_job_id, v_dept_id);

    -- 4) обновляем сотрудника на новую должность и новую "дату найма"
    UPDATE employees
    SET hire_date = current_date,
        job_id    = p_new_job_id,
        salary    = v_new_min_sal + 500
    WHERE employee_id = p_employee_id;
END;
$$;
```

b. Отключите триггеры на таблицах `EMPLOYEES`, `JOBS`, `JOB_HISTORY`.

Ответ:
```sql
ALTER TABLE employees    DISABLE TRIGGER USER;
ALTER TABLE jobs         DISABLE TRIGGER USER;
ALTER TABLE job_history  DISABLE TRIGGER USER;
```

c. Выполните процедуру с параметрами:
- `employee_id`: `106`
- `job_id`: `'SY_ANAL'`

Ответ:
```sql
CALL add_job_hist(106, 'SY_ANAL');
```

Вставьте скриншот результата выполнения.
![Результат выполнения процедуры](./images/sem08_01.png)

d. Выполните запросы для проверки изменений в таблицах `JOB_HISTORY` и `EMPLOYEES`.

Ответ:
```sql
-- история по сотруднику
SELECT *
FROM job_history
WHERE employee_id = 106
ORDER BY start_date DESC;

-- текущие данные сотрудника
SELECT employee_id, hire_date, job_id, salary, department_id
FROM employees
WHERE employee_id = 106;

```

Вставьте скриншоты результатов.
![Результат выполнения запроса](./images/sem08_02.png)

e. Зафиксируйте изменения (commit).

f. Включите триггеры обратно.

Ответ:
```sql
COMMIT;
ALTER TABLE employees    ENABLE TRIGGER USER;
ALTER TABLE jobs         ENABLE TRIGGER USER;
ALTER TABLE job_history  ENABLE TRIGGER USER;

```

---

### Задание 3. Создание хранимой процедуры.

**Цель:** Обновить диапазон зарплат для указанной должности с обработкой исключений.

a. Создайте процедуру `UPD_JOBSAL`, принимающую три параметра:
- Идентификатор должности (`job_id`),
- Новую минимальную зарплату (`min_salary`),
- Новую максимальную зарплату (`max_salary`).

Добавьте обработку исключений:
- Если указан несуществующий идентификатор должности;
- Если максимальная зарплата меньше минимальной;
- Если строка заблокирована (используйте FOR UPDATE NOWAIT).

Ответ:
```sql
CREATE OR REPLACE PROCEDURE upd_jobsal(
    p_job_id     varchar,
    p_min_salary integer,
    p_max_salary integer
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- 1) проверка max/min
    IF p_max_salary < p_min_salary THEN
        RAISE EXCEPTION 'max_salary (%) меньше min_salary (%)', p_max_salary, p_min_salary;
    END IF;

    -- 2) пытаемся залочить строку (и одновременно проверить, что должность существует)
    BEGIN
        PERFORM 1
        FROM jobs
        WHERE job_id = p_job_id
        FOR UPDATE NOWAIT;

        IF NOT FOUND THEN
            RAISE EXCEPTION 'Должность с job_id=% не найдена', p_job_id;
        END IF;

    EXCEPTION
        WHEN lock_not_available THEN
            RAISE EXCEPTION 'Строка jobs для job_id=% сейчас заблокирована (FOR UPDATE NOWAIT)', p_job_id;
    END;

    -- 3) обновляем
    UPDATE jobs
    SET min_salary = p_min_salary,
        max_salary = p_max_salary
    WHERE job_id = p_job_id;
END;
$$;

```

b. Выполните процедуру с параметрами: `job_id`='SY_ANAL', `min_salary`=7000, `max_salary`=140 (ожидается ошибка).

Вставьте скриншот ошибки.
![Результат выполнения процедуры](./images/sem08_03.png)

c. Отключите триггеры на таблицах `EMPLOYEES`, `JOBS`.

Ответ:
```sql
ALTER TABLE employees DISABLE TRIGGER USER;
ALTER TABLE jobs      DISABLE TRIGGER USER;

```

d. Повторно выполните процедуру с корректными параметрами: `min_salary`=7000, `max_salary`=14000.

Ответ:
```sql
CALL upd_jobsal('SY_ANAL', 7000, 14000);
```

Вставьте скриншот результата выполнения.
![Результат выполнения процедуры](./images/sem08_04.png)

e. Проверьте изменения в таблице `JOBS`.

Вставьте скриншот изменений.
![Результат выполнения запроса](./images/sem08_05.png)

f. Зафиксируйте изменения и включите триггеры обратно.

Ответ:
```sql
COMMIT;

ALTER TABLE employees ENABLE TRIGGER USER;
ALTER TABLE jobs      ENABLE TRIGGER USER;

```

---

### Задание 4. Создание хранимой функции.

**Цель:** Рассчитать стаж сотрудника.

a. Создайте функцию `GET_YEARS_SERVICE`, принимающую идентификатор сотрудника и возвращающую его стаж работы (в годах). Добавьте обработку исключений на случай несуществующего сотрудника.

Ответ:
```sql
CREATE OR REPLACE FUNCTION get_years_service(p_employee_id integer)
RETURNS integer
LANGUAGE plpgsql
AS $$
DECLARE
    v_start_date date;
BEGIN
    -- берём самую раннюю дату (из текущей записи + истории)
    SELECT MIN(dt)
    INTO v_start_date
    FROM (
        SELECT hire_date AS dt
        FROM employees
        WHERE employee_id = p_employee_id

        UNION ALL

        SELECT start_date AS dt
        FROM job_history
        WHERE employee_id = p_employee_id
    ) s;

    IF v_start_date IS NULL THEN
        RAISE EXCEPTION 'Сотрудник с employee_id=% не найден', p_employee_id;
    END IF;

    RETURN EXTRACT(YEAR FROM age(current_date, v_start_date))::int;
END;
$$;

```

b. Вызовите функцию для сотрудника с ID 999, используя RAISE NOTICE (ожидается ошибка).

Ответ:
```sql
DO $$
BEGIN
    RAISE NOTICE 'Years service = %', get_years_service(999);
END;
$$;

```

Вставьте скриншот результата выполнения.
![Результат выполнения функции](./images/sem08_06.png)

c. Вызовите функцию для сотрудника с ID 105.

Ответ:
```sql
DO $$
BEGIN
    RAISE NOTICE 'Years service = %', get_years_service(105);
END;
$$;

```

Вставьте скриншот результата выполнения.
![Результат выполнения функции](./images/sem08_07.png)

d. Проверьте корректность данных запросом из таблиц `JOB_HISTORY` и `EMPLOYEES`.

Вставьте скриншот результата.
![Результат выполнения запроса](./images/sem08_08.png)

---

### Задание 5. Создание хранимой функции.

**Цель:** Получить количество уникальных должностей сотрудника.

a. Создайте функцию `GET_JOB_COUNT`, возвращающую количество уникальных должностей, на которых работал сотрудник (включая текущую). Используйте UNION и DISTINCT. Добавьте обработку исключений для несуществующего сотрудника.

Ответ:
```sql
CREATE OR REPLACE FUNCTION get_job_count(p_employee_id integer)
RETURNS integer
LANGUAGE plpgsql
AS $$
DECLARE
    v_cnt integer;
BEGIN
    -- проверим, что сотрудник существует
    PERFORM 1
    FROM employees
    WHERE employee_id = p_employee_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Сотрудник с employee_id=% не найден', p_employee_id;
    END IF;

    SELECT COUNT(DISTINCT job_id)
    INTO v_cnt
    FROM (
        SELECT job_id
        FROM job_history
        WHERE employee_id = p_employee_id
        UNION
        SELECT job_id
        FROM employees
        WHERE employee_id = p_employee_id
    ) t;

    RETURN v_cnt;
END;
$$;

```

b. Вызовите функцию для сотрудника с ID 176.

Ответ:
```sql
SELECT get_job_count(176);

```

Вставьте скриншот результата выполнения.
![Результат выполнения функции](./images/sem08_09.png)

---

### Задание 6. Создание триггера.

**Цель:** Проверить, что изменение зарплат должности не выводит текущие зарплаты сотрудников за новые пределы.

a. Создайте триггер `CHECK_SAL_RANGE`, срабатывающий перед обновлением столбцов `MIN_SALARY` и `MAX_SALARY` таблицы `JOBS`. Триггер должен проверять текущие зарплаты сотрудников и выдавать исключение, если новая зарплата выходит за пределы заданного диапазона.

Ответ:
```sql
CREATE OR REPLACE FUNCTION check_sal_range_fn()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM employees e
        WHERE e.job_id = NEW.job_id
          AND (
              (NEW.min_salary IS NOT NULL AND e.salary < NEW.min_salary)
              OR
              (NEW.max_salary IS NOT NULL AND e.salary > NEW.max_salary)
          )
    ) THEN
        RAISE EXCEPTION
            'Нельзя поставить диапазон [%..%] для %, есть сотрудники с salary вне диапазона',
            NEW.min_salary, NEW.max_salary, NEW.job_id;
    END IF;

    RETURN NEW;
END;
$$;
DROP TRIGGER IF EXISTS check_sal_range ON jobs;

CREATE TRIGGER check_sal_range
BEFORE UPDATE OF min_salary, max_salary
ON jobs
FOR EACH ROW
EXECUTE FUNCTION check_sal_range_fn();

```

b. Протестируйте триггер с диапазоном от 10000 до 20000 для должности AC_ACCOUNT (ожидается ошибка).

Ответ:
```sql
UPDATE jobs
SET min_salary = 10000,
    max_salary = 20000
WHERE job_id = 'AC_ACCOUNT';

```

Вставьте скриншот ошибки.
![Результат выполнения триггера](./images/sem08_10.png)

c. Затем установите диапазон от 8000 до 15000 и объясните результат.

Вставьте скриншот результата и напишите объяснение.
![Результат выполнения триггера](./images/sem08_11.png)

Объяснение:
```markdown
Триггер пропустил обновление, потому что после установки диапазона 8000..15000
все текущие зарплаты сотрудников на должности AC_ACCOUNT попадают внутрь этого диапазона.
В варианте 10000..20000 была ошибка, потому что нашлись сотрудники AC_ACCOUNT с salary < 10000
(то есть новая min_salary “отрезала” их зарплаты снизу).
```

---

