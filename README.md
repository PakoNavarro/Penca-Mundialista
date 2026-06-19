# ⚽ EXEL DE LA PENCA DEL MUNDIAL 2026
[Penca Del Mundial 2026.xlsx](https://github.com/user-attachments/files/29147538/Penca.Del.Mundial.2026.xlsx)

# 🗃️ BASE DE DATOS EN LENGUAJE SQL
[Uploa-- =============================================================================
--  BASE DE DATOS: PENCA DEL MUNDIAL 2026
--  Descripción: Sistema de pronósticos para la Fase de Grupos del Mundial 2026.
--               Incluye participantes, grupos, equipos, partidos, pronósticos
--               y un resumen de puntajes por jugador.
--  Motor:       SQL estándar (compatible con MySQL / PostgreSQL / SQLite)
-- =============================================================================


-- =============================================================================
-- SECCIÓN 1: CREACIÓN DE TABLAS
-- =============================================================================

-- -----------------------------------------------------------------------------
-- Tabla: REGLAS_PUNTAJE
-- Almacena el sistema de puntuación de la penca.
-- -----------------------------------------------------------------------------
CREATE TABLE reglas_puntaje (
    id_regla      INTEGER      PRIMARY KEY,
    descripcion   VARCHAR(60)  NOT NULL,  -- Nombre del tipo de acierto
    puntos        INTEGER      NOT NULL,  -- Puntos que otorga
    detalle       VARCHAR(200) NOT NULL   -- Explicación de cuándo aplica
);

-- -----------------------------------------------------------------------------
-- Tabla: PARTICIPANTES
-- Jugadores que participan en la penca.
-- -----------------------------------------------------------------------------
CREATE TABLE participantes (
    id_participante  INTEGER      PRIMARY KEY,
    nombre           VARCHAR(50)  NOT NULL UNIQUE
);

-- -----------------------------------------------------------------------------
-- Tabla: GRUPOS
-- Grupos de la fase de grupos del Mundial.
-- -----------------------------------------------------------------------------
CREATE TABLE grupos (
    id_grupo  CHAR(1)     PRIMARY KEY,   -- 'A', 'B', ..., 'L'
    nombre    VARCHAR(10) NOT NULL       -- 'Grupo A', 'Grupo B', etc.
);

-- -----------------------------------------------------------------------------
-- Tabla: EQUIPOS
-- Selecciones participantes del Mundial, vinculadas a su grupo.
-- -----------------------------------------------------------------------------
CREATE TABLE equipos (
    id_equipo  INTEGER     PRIMARY KEY,
    nombre     VARCHAR(50) NOT NULL UNIQUE,
    id_grupo   CHAR(1)     NOT NULL,
    FOREIGN KEY (id_grupo) REFERENCES grupos(id_grupo)
);

-- -----------------------------------------------------------------------------
-- Tabla: PARTIDOS
-- Partidos de la fase de grupos con el resultado real.
-- -----------------------------------------------------------------------------
CREATE TABLE partidos (
    id_partido    INTEGER     PRIMARY KEY,  -- Número oficial del partido (1–72)
    id_grupo      CHAR(1)     NOT NULL,
    equipo1       VARCHAR(50) NOT NULL,     -- Nombre del equipo local
    equipo2       VARCHAR(50) NOT NULL,     -- Nombre del equipo visitante
    goles_eq1     INTEGER,                  -- Goles reales del equipo 1 (NULL si no jugado)
    goles_eq2     INTEGER,                  -- Goles reales del equipo 2 (NULL si no jugado)
    FOREIGN KEY (id_grupo) REFERENCES grupos(id_grupo)
);

-- -----------------------------------------------------------------------------
-- Tabla: PRONOSTICOS
-- Predicciones de cada participante para cada partido, con los puntos obtenidos.
-- -----------------------------------------------------------------------------
CREATE TABLE pronosticos (
    id_pronostico    INTEGER  PRIMARY KEY,
    id_partido       INTEGER  NOT NULL,
    id_participante  INTEGER  NOT NULL,
    pred_goles_eq1   INTEGER  NOT NULL,    -- Goles pronosticados para equipo 1
    pred_goles_eq2   INTEGER  NOT NULL,    -- Goles pronosticados para equipo 2
    puntos_obtenidos INTEGER  NOT NULL DEFAULT 0,
    FOREIGN KEY (id_partido)      REFERENCES partidos(id_partido),
    FOREIGN KEY (id_participante) REFERENCES participantes(id_participante),
    UNIQUE (id_partido, id_participante)   -- Un pronóstico por partido por jugador
);

-- -----------------------------------------------------------------------------
-- Tabla: RESUMEN_PUNTAJE
-- Totales acumulados por participante al finalizar la fase de grupos.
-- -----------------------------------------------------------------------------
CREATE TABLE resumen_puntaje (
    id_participante      INTEGER  PRIMARY KEY,
    exactos              INTEGER  NOT NULL DEFAULT 0,  -- Resultados exactos (+8)
    ganador_mas_dif      INTEGER  NOT NULL DEFAULT 0,  -- Ganador + diferencia (+5)
    solo_ganador         INTEGER  NOT NULL DEFAULT 0,  -- Solo ganador/empate (+3)
    fallos               INTEGER  NOT NULL DEFAULT 0,  -- Pronósticos fallidos (+0)
    partidos_jugados     INTEGER  NOT NULL DEFAULT 0,  -- Total de partidos
    total_puntos         INTEGER  NOT NULL DEFAULT 0,  -- Puntos acumulados
    posicion             INTEGER,                      -- Posición final en la tabla
    FOREIGN KEY (id_participante) REFERENCES participantes(id_participante)
);


-- =============================================================================
-- SECCIÓN 2: INSERCIÓN DE DATOS
-- =============================================================================

-- -----------------------------------------------------------------------------
-- Reglas del sistema de puntuación
-- -----------------------------------------------------------------------------
INSERT INTO reglas_puntaje (id_regla, descripcion, puntos, detalle) VALUES
(1, 'Resultado exacto',          8, 'Acertaste exactamente el marcador (ej: 2-1 y terminó 2-1). ¡Máximo puntaje!'),
(2, 'Ganador + diferencia goles',5, 'Acertaste el ganador y la diferencia de goles (ej: 3-1 y terminó 2-0).'),
(3, 'Solo ganador o empate',     3, 'Acertaste quién gana o el empate, pero no la diferencia (ej: 2-0 y terminó 1-0).'),
(4, 'Fallo',                     0, 'El resultado no coincidió (ej: pronosticaste 2-0 pero terminó 0-1).');

-- -----------------------------------------------------------------------------
-- Participantes de la penca
-- -----------------------------------------------------------------------------
INSERT INTO participantes (id_participante, nombre) VALUES
(1, 'Martina'),
(2, 'Bruno'),
(3, 'Valentina'),
(4, 'Sebastián'),
(5, 'Lucía');

-- -----------------------------------------------------------------------------
-- Grupos del Mundial
-- -----------------------------------------------------------------------------
INSERT INTO grupos (id_grupo, nombre) VALUES
('A', 'Grupo A'),
('B', 'Grupo B'),
('C', 'Grupo C'),
('D', 'Grupo D'),
('E', 'Grupo E'),
('F', 'Grupo F'),
('G', 'Grupo G'),
('H', 'Grupo H'),
('I', 'Grupo I'),
('J', 'Grupo J'),
('K', 'Grupo K'),
('L', 'Grupo L');

-- -----------------------------------------------------------------------------
-- Equipos por grupo
-- -----------------------------------------------------------------------------
INSERT INTO equipos (id_equipo, nombre, id_grupo) VALUES
( 1, 'México',           'A'),
( 2, 'Sudáfrica',        'A'),
( 3, 'Corea del Sur',    'A'),
( 4, 'Rep. Checa',       'A'),
( 5, 'Canadá',           'B'),
( 6, 'Bosnia',           'B'),
( 7, 'Qatar',            'B'),
( 8, 'Suiza',            'B'),
( 9, 'Brasil',           'C'),
(10, 'Marruecos',        'C'),
(11, 'Haití',            'C'),
(12, 'Escocia',          'C'),
(13, 'USA',              'D'),
(14, 'Paraguay',         'D'),
(15, 'Australia',        'D'),
(16, 'Turquía',          'D'),
(17, 'Alemania',         'E'),
(18, 'Curazao',          'E'),
(19, 'Costa de Marfil',  'E'),
(20, 'Ecuador',          'E'),
(21, 'Países Bajos',     'F'),
(22, 'Japón',            'F'),
(23, 'Suecia',           'F'),
(24, 'Túnez',            'F'),
(25, 'Bélgica',          'G'),
(26, 'Egipto',           'G'),
(27, 'IR Irán',          'G'),
(28, 'Nueva Zelanda',    'G'),
(29, 'España',           'H'),
(30, 'Cabo Verde',       'H'),
(31, 'Arabia Saudita',   'H'),
(32, 'Uruguay',          'H'),
(33, 'Francia',          'I'),
(34, 'Senegal',          'I'),
(35, 'Irak',             'I'),
(36, 'Noruega',          'I'),
(37, 'Argentina',        'J'),
(38, 'Argelia',          'J'),
(39, 'Austria',          'J'),
(40, 'Jordania',         'J'),
(41, 'Portugal',         'K'),
(42, 'RD Congo',         'K'),
(43, 'Uzbekistán',       'K'),
(44, 'Colombia',         'K'),
(45, 'Inglaterra',       'L'),
(46, 'Croacia',          'L'),
(47, 'Ghana',            'L'),
(48, 'Panamá',           'L');

-- -----------------------------------------------------------------------------
-- Partidos (resultado real: goles_eq1 - goles_eq2)
-- -----------------------------------------------------------------------------
INSERT INTO partidos (id_partido, id_grupo, equipo1, equipo2, goles_eq1, goles_eq2) VALUES
-- GRUPO A
( 1, 'A', 'México',           'Sudáfrica',        0, 2),
( 2, 'A', 'México',           'Corea del Sur',    2, 0),
( 3, 'A', 'México',           'Rep. Checa',        0, 2),
( 4, 'A', 'Sudáfrica',        'Corea del Sur',    0, 0),
( 5, 'A', 'Sudáfrica',        'Rep. Checa',        1, 3),
( 6, 'A', 'Corea del Sur',    'Rep. Checa',        3, 1),
-- GRUPO B
( 7, 'B', 'Canadá',           'Bosnia',            3, 1),
( 8, 'B', 'Canadá',           'Qatar',             3, 2),
( 9, 'B', 'Canadá',           'Suiza',             2, 1),
(10, 'B', 'Bosnia',           'Qatar',             3, 0),
(11, 'B', 'Bosnia',           'Suiza',             3, 0),
(12, 'B', 'Qatar',            'Suiza',             3, 1),
-- GRUPO C
(13, 'C', 'Brasil',           'Marruecos',         2, 0),
(14, 'C', 'Brasil',           'Haití',             2, 2),
(15, 'C', 'Brasil',           'Escocia',           0, 2),
(16, 'C', 'Marruecos',        'Haití',             0, 3),
(17, 'C', 'Marruecos',        'Escocia',           3, 2),
(18, 'C', 'Haití',            'Escocia',           2, 3),
-- GRUPO D
(19, 'D', 'USA',              'Paraguay',          1, 1),
(20, 'D', 'USA',              'Australia',         2, 2),
(21, 'D', 'USA',              'Turquía',           0, 2),
(22, 'D', 'Paraguay',         'Australia',         2, 2),
(23, 'D', 'Paraguay',         'Turquía',           1, 0),
(24, 'D', 'Australia',        'Turquía',           0, 1),
-- GRUPO E
(25, 'E', 'Alemania',         'Curazao',           0, 0),
(26, 'E', 'Alemania',         'Costa de Marfil',   0, 3),
(27, 'E', 'Alemania',         'Ecuador',           2, 3),
(28, 'E', 'Curazao',          'Costa de Marfil',   2, 3),
(29, 'E', 'Curazao',          'Ecuador',           0, 0),
(30, 'E', 'Costa de Marfil',  'Ecuador',           2, 2),
-- GRUPO F
(31, 'F', 'Países Bajos',     'Japón',             3, 2),
(32, 'F', 'Países Bajos',     'Suecia',            1, 3),
(33, 'F', 'Países Bajos',     'Túnez',             0, 1),
(34, 'F', 'Japón',            'Suecia',            1, 2),
(35, 'F', 'Japón',            'Túnez',             1, 1),
(36, 'F', 'Suecia',           'Túnez',             2, 3),
-- GRUPO G
(37, 'G', 'Bélgica',          'Egipto',            0, 2),
(38, 'G', 'Bélgica',          'IR Irán',           2, 2),
(39, 'G', 'Bélgica',          'Nueva Zelanda',     3, 1),
(40, 'G', 'Egipto',           'IR Irán',           0, 2),
(41, 'G', 'Egipto',           'Nueva Zelanda',     2, 3),
(42, 'G', 'IR Irán',          'Nueva Zelanda',     3, 1),
-- GRUPO H
(43, 'H', 'España',           'Cabo Verde',        2, 0),
(44, 'H', 'España',           'Arabia Saudita',    2, 1),
(45, 'H', 'España',           'Uruguay',           0, 3),
(46, 'H', 'Cabo Verde',       'Arabia Saudita',    1, 1),
(47, 'H', 'Cabo Verde',       'Uruguay',           0, 2),
(48, 'H', 'Arabia Saudita',   'Uruguay',           0, 2),
-- GRUPO I
(49, 'I', 'Francia',          'Senegal',           1, 0),
(50, 'I', 'Francia',          'Irak',              2, 3),
(51, 'I', 'Francia',          'Noruega',           1, 2),
(52, 'I', 'Senegal',          'Irak',              2, 3),
(53, 'I', 'Senegal',          'Noruega',           0, 2),
(54, 'I', 'Irak',             'Noruega',           0, 3),
-- GRUPO J
(55, 'J', 'Argentina',        'Argelia',           1, 2),
(56, 'J', 'Argentina',        'Austria',           3, 0),
(57, 'J', 'Argentina',        'Jordania',          0, 3),
(58, 'J', 'Argelia',          'Austria',           0, 2),
(59, 'J', 'Argelia',          'Jordania',          2, 2),
(60, 'J', 'Austria',          'Jordania',          2, 2),
-- GRUPO K
(61, 'K', 'Portugal',         'RD Congo',          2, 3),
(62, 'K', 'Portugal',         'Uzbekistán',        1, 1),
(63, 'K', 'Portugal',         'Colombia',          2, 1),
(64, 'K', 'RD Congo',         'Uzbekistán',        1, 0),
(65, 'K', 'RD Congo',         'Colombia',          0, 0),
(66, 'K', 'Uzbekistán',       'Colombia',          0, 1),
-- GRUPO L
(67, 'L', 'Inglaterra',       'Croacia',           1, 2),
(68, 'L', 'Inglaterra',       'Ghana',             0, 2),
(69, 'L', 'Inglaterra',       'Panamá',            1, 1),
(70, 'L', 'Croacia',          'Ghana',             1, 0),
(71, 'L', 'Croacia',          'Panamá',            0, 3),
(72, 'L', 'Ghana',            'Panamá',            0, 2);

-- -----------------------------------------------------------------------------
-- Pronósticos de los 5 participantes (pred_eq1 - pred_eq2 | puntos obtenidos)
-- Participantes: 1=Martina, 2=Bruno, 3=Valentina, 4=Sebastián, 5=Lucía
-- -----------------------------------------------------------------------------
INSERT INTO pronosticos (id_pronostico, id_partido, id_participante, pred_goles_eq1, pred_goles_eq2, puntos_obtenidos) VALUES
-- PARTIDO 1: México vs Sudáfrica (real 0-2)
(  1,  1, 1, 0, 2, 8),  -- Martina
(  2,  1, 2, 3, 0, 0),  -- Bruno
(  3,  1, 3, 0, 2, 8),  -- Valentina
(  4,  1, 4, 0, 2, 8),  -- Sebastián
(  5,  1, 5, 2, 2, 0),  -- Lucía
-- PARTIDO 2: México vs Corea del Sur (real 2-0)
(  6,  2, 1, 1, 0, 3),
(  7,  2, 2, 2, 0, 8),
(  8,  2, 3, 2, 0, 8),
(  9,  2, 4, 1, 0, 3),
( 10,  2, 5, 1, 2, 0),
-- PARTIDO 3: México vs Rep. Checa (real 0-2)
( 11,  3, 1, 0, 0, 0),
( 12,  3, 2, 0, 2, 8),
( 13,  3, 3, 0, 3, 3),
( 14,  3, 4, 0, 3, 3),
( 15,  3, 5, 1, 2, 3),
-- PARTIDO 4: Sudáfrica vs Corea del Sur (real 0-0)
( 16,  4, 1, 2, 1, 0),
( 17,  4, 2, 0, 0, 8),
( 18,  4, 3, 2, 0, 0),
( 19,  4, 4, 0, 0, 8),
( 20,  4, 5, 0, 0, 8),
-- PARTIDO 5: Sudáfrica vs Rep. Checa (real 1-3)
( 21,  5, 1, 3, 1, 0),
( 22,  5, 2, 1, 2, 3),
( 23,  5, 3, 2, 0, 0),
( 24,  5, 4, 0, 0, 0),
( 25,  5, 5, 1, 3, 8),
-- PARTIDO 6: Corea del Sur vs Rep. Checa (real 3-1)
( 26,  6, 1, 0, 1, 0),
( 27,  6, 2, 3, 2, 3),
( 28,  6, 3, 1, 2, 0),
( 29,  6, 4, 3, 1, 8),
( 30,  6, 5, 0, 3, 0),
-- PARTIDO 7: Canadá vs Bosnia (real 3-1)
( 31,  7, 1, 1, 3, 0),
( 32,  7, 2, 3, 1, 8),
( 33,  7, 3, 3, 1, 8),
( 34,  7, 4, 0, 2, 0),
( 35,  7, 5, 2, 1, 3),
-- PARTIDO 8: Canadá vs Qatar (real 3-2)
( 36,  8, 1, 0, 2, 0),
( 37,  8, 2, 2, 3, 0),
( 38,  8, 3, 2, 0, 3),
( 39,  8, 4, 2, 1, 5),
( 40,  8, 5, 3, 0, 3),
-- PARTIDO 9: Canadá vs Suiza (real 2-1)
( 41,  9, 1, 3, 1, 3),
( 42,  9, 2, 0, 2, 0),
( 43,  9, 3, 3, 0, 3),
( 44,  9, 4, 1, 3, 0),
( 45,  9, 5, 1, 0, 5),
-- PARTIDO 10: Bosnia vs Qatar (real 3-0)
( 46, 10, 1, 0, 3, 0),
( 47, 10, 2, 3, 1, 3),
( 48, 10, 3, 3, 0, 8),
( 49, 10, 4, 0, 1, 0),
( 50, 10, 5, 3, 2, 3),
-- PARTIDO 11: Bosnia vs Suiza (real 3-0)
( 51, 11, 1, 0, 0, 0),
( 52, 11, 2, 0, 2, 0),
( 53, 11, 3, 3, 1, 3),
( 54, 11, 4, 3, 0, 8),
( 55, 11, 5, 2, 2, 0),
-- PARTIDO 12: Qatar vs Suiza (real 3-1)
( 56, 12, 1, 0, 0, 0),
( 57, 12, 2, 0, 0, 0),
( 58, 12, 3, 2, 1, 3),
( 59, 12, 4, 2, 0, 5),
( 60, 12, 5, 1, 3, 0),
-- PARTIDO 13: Brasil vs Marruecos (real 2-0)
( 61, 13, 1, 2, 0, 8),
( 62, 13, 2, 2, 0, 8),
( 63, 13, 3, 0, 1, 0),
( 64, 13, 4, 2, 0, 8),
( 65, 13, 5, 1, 1, 0),
-- PARTIDO 14: Brasil vs Haití (real 2-2)
( 66, 14, 1, 2, 2, 8),
( 67, 14, 2, 1, 0, 0),
( 68, 14, 3, 2, 0, 0),
( 69, 14, 4, 2, 2, 8),
( 70, 14, 5, 0, 3, 0),
-- PARTIDO 15: Brasil vs Escocia (real 0-2)
( 71, 15, 1, 3, 1, 0),
( 72, 15, 2, 1, 1, 0),
( 73, 15, 3, 0, 2, 8),
( 74, 15, 4, 1, 2, 3),
( 75, 15, 5, 2, 2, 0),
-- PARTIDO 16: Marruecos vs Haití (real 0-3)
( 76, 16, 1, 0, 3, 8),
( 77, 16, 2, 1, 3, 3),
( 78, 16, 3, 1, 3, 3),
( 79, 16, 4, 0, 1, 3),
( 80, 16, 5, 0, 3, 8),
-- PARTIDO 17: Marruecos vs Escocia (real 3-2)
( 81, 17, 1, 2, 2, 0),
( 82, 17, 2, 2, 3, 0),
( 83, 17, 3, 1, 0, 5),
( 84, 17, 4, 1, 1, 0),
( 85, 17, 5, 3, 2, 8),
-- PARTIDO 18: Haití vs Escocia (real 2-3)
( 86, 18, 1, 1, 3, 3),
( 87, 18, 2, 3, 0, 0),
( 88, 18, 3, 2, 3, 8),
( 89, 18, 4, 2, 0, 0),
( 90, 18, 5, 2, 3, 8),
-- PARTIDO 19: USA vs Paraguay (real 1-1)
( 91, 19, 1, 0, 3, 0),
( 92, 19, 2, 2, 1, 0),
( 93, 19, 3, 1, 1, 8),
( 94, 19, 4, 2, 2, 5),
( 95, 19, 5, 1, 1, 8),
-- PARTIDO 20: USA vs Australia (real 2-2)
( 96, 20, 1, 0, 0, 5),
( 97, 20, 2, 2, 3, 0),
( 98, 20, 3, 1, 2, 0),
( 99, 20, 4, 1, 2, 0),
(100, 20, 5, 0, 2, 0),
-- PARTIDO 21: USA vs Turquía (real 0-2)
(101, 21, 1, 0, 1, 3),
(102, 21, 2, 0, 1, 3),
(103, 21, 3, 0, 2, 8),
(104, 21, 4, 2, 1, 0),
(105, 21, 5, 0, 2, 8),
-- PARTIDO 22: Paraguay vs Australia (real 2-2)
(106, 22, 1, 2, 2, 8),
(107, 22, 2, 0, 2, 0),
(108, 22, 3, 2, 0, 0),
(109, 22, 4, 2, 2, 8),
(110, 22, 5, 1, 2, 0),
-- PARTIDO 23: Paraguay vs Turquía (real 1-0)
(111, 23, 1, 3, 2, 3),
(112, 23, 2, 1, 0, 8),
(113, 23, 3, 0, 0, 0),
(114, 23, 4, 0, 2, 0),
(115, 23, 5, 3, 1, 3),
-- PARTIDO 24: Australia vs Turquía (real 0-1)
(116, 24, 1, 3, 1, 0),
(117, 24, 2, 2, 3, 0),
(118, 24, 3, 0, 1, 8),
(119, 24, 4, 2, 0, 0),
(120, 24, 5, 0, 2, 3),
-- PARTIDO 25: Alemania vs Curazao (real 0-0)
(121, 25, 1, 0, 0, 8),
(122, 25, 2, 2, 1, 0),
(123, 25, 3, 2, 0, 0),
(124, 25, 4, 3, 0, 0),
(125, 25, 5, 1, 0, 0),
-- PARTIDO 26: Alemania vs Costa de Marfil (real 0-3)
(126, 26, 1, 0, 0, 0),
(127, 26, 2, 2, 1, 0),
(128, 26, 3, 0, 1, 3),
(129, 26, 4, 1, 3, 3),
(130, 26, 5, 0, 1, 3),
-- PARTIDO 27: Alemania vs Ecuador (real 2-3)
(131, 27, 1, 1, 3, 3),
(132, 27, 2, 3, 2, 0),
(133, 27, 3, 1, 3, 3),
(134, 27, 4, 0, 2, 3),
(135, 27, 5, 0, 3, 3),
-- PARTIDO 28: Curazao vs Costa de Marfil (real 2-3)
(136, 28, 1, 1, 3, 3),
(137, 28, 2, 2, 1, 0),
(138, 28, 3, 0, 1, 3),
(139, 28, 4, 0, 1, 3),
(140, 28, 5, 1, 3, 3),
-- PARTIDO 29: Curazao vs Ecuador (real 0-0)
(141, 29, 1, 0, 0, 8),
(142, 29, 2, 0, 2, 0),
(143, 29, 3, 0, 2, 0),
(144, 29, 4, 0, 2, 0),
(145, 29, 5, 0, 0, 8),
-- PARTIDO 30: Costa de Marfil vs Ecuador (real 2-2)
(146, 30, 1, 0, 2, 0),
(147, 30, 2, 0, 2, 0),
(148, 30, 3, 2, 1, 0),
(149, 30, 4, 1, 2, 0),
(150, 30, 5, 1, 1, 5),
-- PARTIDO 31: Países Bajos vs Japón (real 3-2)
(151, 31, 1, 0, 1, 0),
(152, 31, 2, 1, 0, 3),
(153, 31, 3, 3, 0, 3),
(154, 31, 4, 2, 0, 3),
(155, 31, 5, 2, 1, 5),
-- PARTIDO 32: Países Bajos vs Suecia (real 1-3)
(156, 32, 1, 0, 2, 3),
(157, 32, 2, 2, 0, 0),
(158, 32, 3, 1, 2, 0),
(159, 32, 4, 0, 1, 5),
(160, 32, 5, 0, 1, 5),
-- PARTIDO 33: Países Bajos vs Túnez (real 0-1)
(161, 33, 1, 2, 0, 0),
(162, 33, 2, 2, 3, 0),
(163, 33, 3, 0, 1, 8),
(164, 33, 4, 1, 3, 3),
(165, 33, 5, 0, 2, 3),
-- PARTIDO 34: Japón vs Suecia (real 1-2)
(166, 34, 1, 3, 2, 3),
(167, 34, 2, 3, 2, 3),
(168, 34, 3, 0, 2, 3),
(169, 34, 4, 0, 3, 3),
(170, 34, 5, 0, 2, 3),
-- PARTIDO 35: Japón vs Túnez (real 1-1)
(171, 35, 1, 2, 1, 0),
(172, 35, 2, 1, 1, 8),
(173, 35, 3, 0, 2, 0),
(174, 35, 4, 2, 1, 0),
(175, 35, 5, 1, 0, 3),
-- PARTIDO 36: Suecia vs Túnez (real 2-3)
(176, 36, 1, 0, 1, 3),
(177, 36, 2, 1, 3, 3),
(178, 36, 3, 1, 3, 3),
(179, 36, 4, 2, 0, 0),
(180, 36, 5, 1, 2, 0),
-- PARTIDO 37: Bélgica vs Egipto (real 0-2)
(181, 37, 1, 3, 1, 0),
(182, 37, 2, 2, 0, 0),
(183, 37, 3, 0, 2, 8),
(184, 37, 4, 0, 3, 3),
(185, 37, 5, 0, 1, 3),
-- PARTIDO 38: Bélgica vs IR Irán (real 2-2)
(186, 38, 1, 2, 2, 8),
(187, 38, 2, 3, 1, 0),
(188, 38, 3, 2, 1, 0),
(189, 38, 4, 2, 2, 8),
(190, 38, 5, 1, 2, 0),
-- PARTIDO 39: Bélgica vs Nueva Zelanda (real 3-1)
(191, 39, 1, 3, 1, 8),
(192, 39, 2, 2, 2, 0),
(193, 39, 3, 3, 0, 3),
(194, 39, 4, 3, 1, 8),
(195, 39, 5, 3, 2, 3),
-- PARTIDO 40: Egipto vs IR Irán (real 0-2)
(196, 40, 1, 0, 2, 8),
(197, 40, 2, 1, 1, 0),
(198, 40, 3, 2, 0, 0),
(199, 40, 4, 0, 2, 8),
(200, 40, 5, 2, 1, 0),
-- PARTIDO 41: Egipto vs Nueva Zelanda (real 2-3)
(201, 41, 1, 1, 3, 3),
(202, 41, 2, 2, 3, 8),
(203, 41, 3, 1, 3, 3),
(204, 41, 4, 2, 1, 0),
(205, 41, 5, 0, 3, 3),
-- PARTIDO 42: IR Irán vs Nueva Zelanda (real 3-1)
(206, 42, 1, 3, 1, 8),
(207, 42, 2, 3, 2, 3),
(208, 42, 3, 3, 0, 3),
(209, 42, 4, 3, 2, 3),
(210, 42, 5, 3, 0, 3),
-- PARTIDO 43: España vs Cabo Verde (real 2-0)
(211, 43, 1, 2, 0, 8),
(212, 43, 2, 3, 2, 3),
(213, 43, 3, 2, 0, 8),
(214, 43, 4, 1, 0, 3),
(215, 43, 5, 2, 1, 5),
-- PARTIDO 44: España vs Arabia Saudita (real 2-1)
(216, 44, 1, 3, 0, 3),
(217, 44, 2, 2, 1, 8),
(218, 44, 3, 3, 0, 3),
(219, 44, 4, 3, 0, 3),
(220, 44, 5, 2, 0, 5),
-- PARTIDO 45: España vs Uruguay (real 0-3)
(221, 45, 1, 0, 1, 3),
(222, 45, 2, 0, 2, 3),
(223, 45, 3, 0, 3, 8),
(224, 45, 4, 0, 3, 8),
(225, 45, 5, 1, 2, 0),
-- PARTIDO 46: Cabo Verde vs Arabia Saudita (real 1-1)
(226, 46, 1, 2, 0, 0),
(227, 46, 2, 2, 2, 5),
(228, 46, 3, 1, 1, 8),
(229, 46, 4, 1, 1, 8),
(230, 46, 5, 0, 1, 0),
-- PARTIDO 47: Cabo Verde vs Uruguay (real 0-2)
(231, 47, 1, 0, 2, 8),
(232, 47, 2, 0, 1, 3),
(233, 47, 3, 2, 1, 0),
(234, 47, 4, 0, 2, 8),
(235, 47, 5, 1, 1, 0),
-- PARTIDO 48: Arabia Saudita vs Uruguay (real 0-2)
(236, 48, 1, 0, 2, 8),
(237, 48, 2, 0, 1, 3),
(238, 48, 3, 0, 2, 8),
(239, 48, 4, 0, 3, 3),
(240, 48, 5, 0, 3, 3),
-- PARTIDO 49: Francia vs Senegal (real 1-0)
(241, 49, 1, 1, 0, 8),
(242, 49, 2, 1, 2, 0),
(243, 49, 3, 0, 0, 0),
(244, 49, 4, 2, 2, 0),
(245, 49, 5, 1, 0, 8),
-- PARTIDO 50: Francia vs Irak (real 2-3)
(246, 50, 1, 3, 1, 0),
(247, 50, 2, 2, 3, 8),
(248, 50, 3, 2, 2, 0),
(249, 50, 4, 2, 2, 0),
(250, 50, 5, 1, 2, 5),
-- PARTIDO 51: Francia vs Noruega (real 1-2)
(251, 51, 1, 3, 2, 0),
(252, 51, 2, 0, 2, 3),
(253, 51, 3, 0, 1, 5),
(254, 51, 4, 1, 3, 3),
(255, 51, 5, 1, 2, 8),
-- PARTIDO 52: Senegal vs Irak (real 2-3)
(256, 52, 1, 3, 1, 0),
(257, 52, 2, 3, 2, 0),
(258, 52, 3, 3, 1, 0),
(259, 52, 4, 3, 0, 0),
(260, 52, 5, 0, 0, 0),
-- PARTIDO 53: Senegal vs Noruega (real 0-2)
(261, 53, 1, 2, 1, 0),
(262, 53, 2, 3, 1, 0),
(263, 53, 3, 1, 3, 5),
(264, 53, 4, 0, 2, 8),
(265, 53, 5, 0, 0, 0),
-- PARTIDO 54: Irak vs Noruega (real 0-3)
(266, 54, 1, 0, 2, 3),
(267, 54, 2, 1, 1, 0),
(268, 54, 3, 3, 0, 0),
(269, 54, 4, 0, 3, 8),
(270, 54, 5, 0, 3, 8),
-- PARTIDO 55: Argentina vs Argelia (real 1-2)
(271, 55, 1, 1, 2, 8),
(272, 55, 2, 1, 2, 8),
(273, 55, 3, 0, 2, 3),
(274, 55, 4, 2, 0, 0),
(275, 55, 5, 0, 3, 3),
-- PARTIDO 56: Argentina vs Austria (real 3-0)
(276, 56, 1, 3, 0, 8),
(277, 56, 2, 2, 1, 3),
(278, 56, 3, 3, 0, 8),
(279, 56, 4, 3, 0, 8),
(280, 56, 5, 1, 3, 0),
-- PARTIDO 57: Argentina vs Jordania (real 0-3)
(281, 57, 1, 0, 3, 8),
(282, 57, 2, 0, 2, 3),
(283, 57, 3, 1, 2, 0),
(284, 57, 4, 1, 1, 0),
(285, 57, 5, 2, 1, 0),
-- PARTIDO 58: Argelia vs Austria (real 0-2)
(286, 58, 1, 2, 3, 3),
(287, 58, 2, 0, 3, 3),
(288, 58, 3, 0, 3, 3),
(289, 58, 4, 2, 1, 0),
(290, 58, 5, 1, 2, 3),
-- PARTIDO 59: Argelia vs Jordania (real 2-2)
(291, 59, 1, 2, 2, 8),
(292, 59, 2, 2, 2, 8),
(293, 59, 3, 1, 1, 5),
(294, 59, 4, 2, 2, 8),
(295, 59, 5, 2, 2, 8),
-- PARTIDO 60: Austria vs Jordania (real 2-2)
(296, 60, 1, 0, 3, 0),
(297, 60, 2, 0, 1, 0),
(298, 60, 3, 2, 3, 0),
(299, 60, 4, 1, 3, 0),
(300, 60, 5, 1, 1, 5),
-- PARTIDO 61: Portugal vs RD Congo (real 2-3)
(301, 61, 1, 2, 3, 8),
(302, 61, 2, 1, 1, 0),
(303, 61, 3, 3, 0, 0),
(304, 61, 4, 3, 1, 0),
(305, 61, 5, 2, 2, 0),
-- PARTIDO 62: Portugal vs Uzbekistán (real 1-1)
(306, 62, 1, 3, 1, 0),
(307, 62, 2, 1, 2, 0),
(308, 62, 3, 3, 1, 0),
(309, 62, 4, 2, 3, 0),
(310, 62, 5, 2, 1, 0),
-- PARTIDO 63: Portugal vs Colombia (real 2-1)
(311, 63, 1, 2, 1, 8),
(312, 63, 2, 1, 2, 0),
(313, 63, 3, 2, 1, 8),
(314, 63, 4, 3, 2, 5),
(315, 63, 5, 0, 0, 0),
-- PARTIDO 64: RD Congo vs Uzbekistán (real 1-0)
(316, 64, 1, 1, 0, 8),
(317, 64, 2, 2, 3, 0),
(318, 64, 3, 1, 2, 0),
(319, 64, 4, 1, 0, 8),
(320, 64, 5, 0, 1, 0),
-- PARTIDO 65: RD Congo vs Colombia (real 0-0)
(321, 65, 1, 3, 2, 0),
(322, 65, 2, 0, 0, 8),
(323, 65, 3, 1, 3, 0),
(324, 65, 4, 1, 2, 0),
(325, 65, 5, 0, 3, 0),
-- PARTIDO 66: Uzbekistán vs Colombia (real 0-1)
(326, 66, 1, 1, 1, 0),
(327, 66, 2, 0, 1, 8),
(328, 66, 3, 1, 0, 0),
(329, 66, 4, 0, 2, 3),
(330, 66, 5, 0, 0, 0),
-- PARTIDO 67: Inglaterra vs Croacia (real 1-2)
(331, 67, 1, 1, 2, 8),
(332, 67, 2, 2, 1, 0),
(333, 67, 3, 2, 2, 0),
(334, 67, 4, 1, 2, 8),
(335, 67, 5, 0, 1, 5),
-- PARTIDO 68: Inglaterra vs Ghana (real 0-2)
(336, 68, 1, 0, 2, 8),
(337, 68, 2, 2, 1, 0),
(338, 68, 3, 2, 1, 0),
(339, 68, 4, 0, 2, 8),
(340, 68, 5, 3, 0, 0),
-- PARTIDO 69: Inglaterra vs Panamá (real 1-1)
(341, 69, 1, 0, 3, 0),
(342, 69, 2, 3, 1, 0),
(343, 69, 3, 1, 3, 0),
(344, 69, 4, 1, 3, 0),
(345, 69, 5, 1, 1, 8),
-- PARTIDO 70: Croacia vs Ghana (real 1-0)
(346, 70, 1, 1, 0, 8),
(347, 70, 2, 3, 2, 5),
(348, 70, 3, 1, 0, 8),
(349, 70, 4, 1, 0, 8),
(350, 70, 5, 1, 0, 8),
-- PARTIDO 71: Croacia vs Panamá (real 0-3)
(351, 71, 1, 0, 3, 8),
(352, 71, 2, 0, 3, 8),
(353, 71, 3, 0, 1, 3),
(354, 71, 4, 0, 3, 8),
(355, 71, 5, 0, 3, 8),
-- PARTIDO 72: Ghana vs Panamá (real 0-2)
(356, 72, 1, 0, 2, 8),
(357, 72, 2, 1, 1, 0),
(358, 72, 3, 0, 3, 3),
(359, 72, 4, 0, 1, 3),
(360, 72, 5, 1, 2, 3);

-- -----------------------------------------------------------------------------
-- Resumen de puntajes (extraído de las hojas 🏆 Posiciones y 📊 Detalle)
-- -----------------------------------------------------------------------------
INSERT INTO resumen_puntaje (id_participante, exactos, ganador_mas_dif, solo_ganador, fallos, partidos_jugados, total_puntos, posicion) VALUES
(1, 27, 2,  9, 34, 72, 253, 2),  -- Martina
(2, 20, 3, 12, 37, 72, 211, 5),  -- Bruno
(3, 19, 7, 12, 34, 72, 223, 4),  -- Valentina
(4, 25, 6, 11, 30, 72, 263, 1),  -- Sebastián
(5, 22, 5, 12, 33, 72, 237, 3);  -- Lucía


-- =============================================================================
-- SECCIÓN 3: CONSULTAS DE EJEMPLO
-- (comentadas para que el alumno pueda ejecutarlas a demanda)
-- =============================================================================

-- -- Tabla de posiciones ordenada
-- SELECT p.nombre,
--        r.exactos              AS resultado_exacto,
--        r.ganador_mas_dif      AS ganador_dif_goles,
--        r.solo_ganador         AS solo_ganador_empate,
--        r.fallos,
--        r.partidos_jugados,
--        r.total_puntos,
--        r.posicion
-- FROM resumen_puntaje r
-- JOIN participantes p ON p.id_participante = r.id_participante
-- ORDER BY r.posicion;

-- -- Pronósticos de todos los jugadores para un partido específico
-- SELECT pa.id_partido,
--        pa.equipo1, pa.goles_eq1, pa.goles_eq2, pa.equipo2,
--        par.nombre        AS jugador,
--        pr.pred_goles_eq1, pr.pred_goles_eq2,
--        pr.puntos_obtenidos
-- FROM pronosticos pr
-- JOIN partidos     pa  ON pa.id_partido       = pr.id_partido
-- JOIN participantes par ON par.id_participante = pr.id_participante
-- WHERE pr.id_partido = 1   -- cambiar por el número de partido deseado
-- ORDER BY pr.puntos_obtenidos DESC;

-- -- Puntaje acumulado por jugador y por grupo
-- SELECT par.nombre AS jugador,
--        p.id_grupo,
--        SUM(pr.puntos_obtenidos) AS puntos_en_grupo
-- FROM pronosticos pr
-- JOIN partidos      p   ON p.id_partido       = pr.id_partido
-- JOIN participantes par ON par.id_participante = pr.id_participante
-- GROUP BY par.nombre, p.id_grupo
-- ORDER BY par.nombre, p.id_grupo;

-- -- Partidos donde algún jugador acertó el resultado exacto
-- SELECT pa.id_partido, pa.equipo1, pa.goles_eq1, pa.goles_eq2, pa.equipo2,
--        par.nombre AS jugador
-- FROM pronosticos pr
-- JOIN partidos      pa  ON pa.id_partido       = pr.id_partido
-- JOIN participantes par ON par.id_participante = pr.id_participante
-- WHERE pr.puntos_obtenidos = 8
-- ORDER BY pa.id_partido;

-- -- Partido con más aciertos exactos
-- SELECT pa.id_partido, pa.equipo1, pa.equipo2,
--        pa.goles_eq1, pa.goles_eq2,
--        COUNT(*) AS cant_exactos
-- FROM pronosticos pr
-- JOIN partidos pa ON pa.id_partido = pr.id_partido
-- WHERE pr.puntos_obtenidos = 8
-- GROUP BY pa.id_partido
-- ORDER BY cant_exactos DESC
-- LIMIT 5;
ding Base De Datos.sql…]()

