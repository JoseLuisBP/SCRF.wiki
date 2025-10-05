```bash
proyecto/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── Makefile                    # Comandos útiles del proyecto
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── requirements-dev.txt    # Dependencias de desarrollo
│   ├── .env.example
│   ├── alembic.ini            # Configuración de Alembic
│   ├── pytest.ini             # Configuración de tests
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py            # Entry point de FastAPI
│   │   │
│   │   ├── api/               # Endpoints organizados
│   │   │   ├── __init__.py
│   │   │   ├── deps.py        # Dependencies compartidas
│   │   │   └── v1/            # Versionado de API
│   │   │       ├── __init__.py
│   │   │       ├── auth.py
│   │   │       ├── users.py
│   │   │       ├── exercises.py
│   │   │       ├── routines.py
│   │   │       └── progress.py
│   │   │
│   │   ├── core/              # Configuraciones core
│   │   │   ├── __init__.py
│   │   │   ├── config.py      # Settings y env vars
│   │   │   ├── security.py    # JWT, hashing, etc.
│   │   │   └── logging.py     # Configuración de logs
│   │   │
│   │   ├── db/                # Database connections
│   │   │   ├── __init__.py
│   │   │   ├── postgresql.py  # SQLAlchemy setup
│   │   │   ├── mongodb.py     # PyMongo setup
│   │   │   └── session.py     # Database sessions
│   │   │
│   │   ├── models/            # SQLAlchemy models
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── exercise.py
│   │   │   ├── routine.py
│   │   │   └── progress.py
│   │   │
│   │   ├── schemas/           # Pydantic schemas
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── exercise.py
│   │   │   ├── routine.py
│   │   │   └── token.py
│   │   │
│   │   ├── services/          # Business logic
│   │   │   ├── __init__.py
│   │   │   ├── user_service.py
│   │   │   ├── exercise_service.py
│   │   │   ├── routine_service.py
│   │   │   ├── gamification_service.py
│   │   │   └── ml_service.py  # CART recommendations
│   │   │
│   │   ├── ml/                # Machine Learning
│   │   │   ├── __init__.py
│   │   │   ├── models/        # Modelos entrenados
│   │   │   │   └── exercise_recommender.pkl
│   │   │   ├── training/      # Scripts de entrenamiento
│   │   │   │   ├── train_cart.py
│   │   │   │   └── evaluate_model.py
│   │   │   └── inference.py   # Predicciones en producción
│   │   │
│   │   ├── utils/             # Utilidades
│   │   │   ├── __init__.py
│   │   │   ├── validators.py
│   │   │   ├── helpers.py
│   │   │   └── exceptions.py
│   │   │
│   │   └── middleware/        # Custom middleware
│   │       ├── __init__.py
│   │       ├── cors.py
│   │       └── error_handler.py
│   │
│   ├── migrations/            # Alembic migrations
│   │   ├── versions/
│   │   └── env.py
│   │
│   └── tests/                 # Tests del backend
│       ├── __init__.py
│       ├── conftest.py
│       ├── test_auth.py
│       ├── test_exercises.py
│       └── test_ml_service.py
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── .env.example
│   ├── .eslintrc.js
│   ├── .prettierrc
│   │
│   ├── public/
│   │   ├── favicon.ico
│   │   └── robots.txt
│   │
│   ├── src/
│   │   ├── main.jsx           # Entry point
│   │   ├── App.jsx
│   │   │
│   │   ├── api/               # API calls
│   │   │   ├── axios.js       # Axios instance configurado
│   │   │   ├── auth.js
│   │   │   ├── exercises.js
│   │   │   ├── routines.js
│   │   │   └── progress.js
│   │   │
│   │   ├── components/        # Componentes reutilizables
│   │   │   ├── common/        # Componentes genéricos
│   │   │   │   ├── Button.jsx
│   │   │   │   ├── Card.jsx
│   │   │   │   └── Loading.jsx
│   │   │   ├── layout/        # Layout components
│   │   │   │   ├── Header.jsx
│   │   │   │   ├── Sidebar.jsx
│   │   │   │   └── Footer.jsx
│   │   │   ├── exercises/     # Componentes de ejercicios
│   │   │   │   ├── ExerciseCard.jsx
│   │   │   │   ├── ExerciseList.jsx
│   │   │   │   └── ExerciseDetail.jsx
│   │   │   └── dashboard/     # Componentes de dashboard
│   │   │       ├── ProgressChart.jsx
│   │   │       └── StatsCard.jsx
│   │   │
│   │   ├── pages/             # Páginas/Vistas
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Exercises.jsx
│   │   │   ├── Routines.jsx
│   │   │   └── Profile.jsx
│   │   │
│   │   ├── context/           # React Context
│   │   │   ├── AuthContext.jsx
│   │   │   └── ThemeContext.jsx
│   │   │
│   │   ├── hooks/             # Custom hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useExercises.js
│   │   │   └── useLocalStorage.js
│   │   │
│   │   ├── utils/             # Utilidades frontend
│   │   │   ├── constants.js
│   │   │   ├── validators.js
│   │   │   └── helpers.js
│   │   │
│   │   ├── styles/            # Estilos globales
│   │   │   ├── global.css
│   │   │   └── theme.js       # MUI theme customization
│   │   │
│   │   └── routes/            # Configuración de rutas
│   │       ├── index.jsx
│   │       └── ProtectedRoute.jsx
│   │
│   └── tests/                 # Tests del frontend
│       └── App.test.jsx
│
├── db/
│   ├── postgresql/
│   │   ├── init.sql           # Schema inicial
│   │   ├── seed.sql           # Datos de prueba
│   │   └── functions.sql      # Funciones y procedures
│   │
│   └── mongodb/
│       ├── init.js            # Colecciones y índices
│       └── seed.js            # Datos multimedia de prueba
│
├── docs/                      # Documentación del proyecto
│   ├── api.md                 # Documentación de API
│   ├── architecture.md        # Arquitectura del sistema
│   ├── deployment.md          # Guía de deployment
│   └── ml_model.md            # Documentación del modelo ML
│
└── scripts/                   # Scripts útiles
    ├── setup.sh               # Setup inicial del proyecto
    ├── backup_db.sh           # Backup de bases de datos
    └── deploy.sh              # Script de deployment
