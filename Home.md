# 1. Conception et modélisation de la base de données
## Dictionnaires des données

### Entité : project

| Attribute | Type | Length/ accuracy | Mandatory | Exemple |
|---|---|---|---|---|
| Name | Text | 200 | Yes | Super project |
| **Unique internal identifier** | Text | 100 | Yes | PRO-123 |
| Start Date(production release date) | Date | Year-Month-Day | Yes | 2024-08-27 | 
| Description | Text | 5000 | No | amazing project |

### Entité : languages and technologies

| Attribute | Type | Length/ accuracy | Mandatory | Exemple |
|---|---|---|---|---|
| **Name** | Text | 50 | Yes | Java |

### Modèle Conceptuel des Données (MCD) 
<img width="1199" height="363" alt="image" src="https://github.com/user-attachments/assets/31bae392-d2b3-449f-9d69-255330bc5281" />

### Modèle Logique des Données Relationnelle (MLD-R)
<img width="987" height="381" alt="image" src="https://github.com/user-attachments/assets/303e91f9-016e-4757-ab4e-7e443a45b60f" />

### Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_languages_technologies(
   name VARCHAR(50),
   PRIMARY KEY(name)
);

CREATE TABLE t_projects(
   unique_internal_identifier VARCHAR(100),
   name VARCHAR(200) NOT NULL,
   description VARCHAR(5000),
   start_date DATE NOT NULL,
   PRIMARY KEY(unique_internal_identifier)
);

CREATE TABLE t_use(
   name VARCHAR(50),
   unique_internal_identifier VARCHAR(50),
   PRIMARY KEY(name, unique_internal_identifier),
   FOREIGN KEY(name) REFERENCES t_languages_technologies(name),
   FOREIGN KEY(unique_internal_identifier) REFERENCES t_projects(unique_internal_identifier)
);
```
## Implémentation de la base de données

### Script DDL de la mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_use;
DROP TABLE IF EXISTS t_languages_technologies;
DROP TABLE IF EXISTS t_projects;

CREATE TABLE t_projects(
  	id INT GENERATED ALWAYS AS IDENTITY,
   	name VARCHAR(200) NOT NULL,
   	unique_internal_identifier VARCHAR(100) NOT NULL,
   	start_date DATE NOT NULL,
   	description VARCHAR(5000),
   	CONSTRAINT t_projects_ukey UNIQUE(unique_internal_identifier),
   	CONSTRAINT t_projects_pkey PRIMARY KEY(id)
);

CREATE TABLE t_languages_technologies(
        id INT GENERATED ALWAYS AS IDENTITY,
   	name VARCHAR(50) NOT NULL,
   	CONSTRAINT t_languages_technologies_ukey UNIQUE(name),
   	CONSTRAINT t_languages_technologies_pkey PRIMARY KEY(id)
);

CREATE TABLE t_use(
        project_id INT,
        lang_tech_id INT,
        CONSTRAINT t_use_pkey PRIMARY KEY(project_id, lang_tech_id),
	CONSTRAINT t_use_ukey UNIQUE(project_id, lang_tech_id),
	CONSTRAINT t_use_project_id_fkey FOREIGN KEY(project_id) REFERENCES t_projects(id),
	CONSTRAINT t_use_lang_tech_id_fkey FOREIGN KEY(lang_tech_id) REFERENCES t_languages_technologies(id)
);

```


### Script DML d'initialisation des données
```sql
DELETE FROM t_projects;
DELETE FROM t_languages_technologies;
DELETE FROM t_use;

INSERT INTO t_projects(name, unique_internal_identifier , start_date , description) 
VALUES ('Amazing project', 'PRO-001', '2024-8-27'::Date, 'Amazing project by dream team'),
('Superb project 2', 'PRO-002', '2024-8-27'::Date, 'Superb project by dream team'),
('Magnificent project 3', 'PRO-003', '2024-8-27'::Date, 'Magnificent project by dream team'),
('素晴らしいプロジェクト 4', 'PRO-004', '2024-8-27'::Date, 'ドリームティームに造られた素晴らしいプロジェクト');

INSERT INTO t_languages_technologies(name) 
VALUES ('JAVA'), ('JAVASCRIPT'), ('Kotlin'), ('Swift');

INSERT INTO t_use(project_id, lang_tech_id) 
VALUES (1, 1), (1, 2), (1, 3), (2, 1), (4, 3), (4, 4);
```
_complete the DML like so:_    
_Use the **UNIQUE** fonctional ids (project_unique_internal_identifier and lang_tech_name) to get the technical ids from the tables_  
_ex: INSERT INTO t_use_  
    _SELECT project_id FROM t_projects_  
    _WHERE project_unique_internal_identifier (...);_


