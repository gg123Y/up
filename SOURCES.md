# HappyFit — полные исходные файлы

Сгенерировано из текущего проекта. Секреты и загруженные файлы исключены.

## 📄 C:\Users\Саня\Desktop\упглеб\package.json

```json
{
  "name": "happyfit", "version": "1.0.0", "private": true, "type": "module",
  "engines": {"node": ">=18"},
  "scripts": {"start":"node server/index.js", "dev":"nodemon server/index.js", "db:setup":"node server/db/setup.js", "db:seed":"node server/db/seed.js", "db:reset":"node server/db/setup.js --reset", "test":"node --test tests/*.test.js", "check":"node scripts/check.js"},
  "dependencies": {"bcryptjs":"^3.0.2","cookie-parser":"^1.4.7","dotenv":"^16.4.7","express":"^4.21.2","jsonwebtoken":"^9.0.2","multer":"^2.0.2","pg":"^8.13.3"},
  "devDependencies": {"nodemon":"^3.1.9","supertest":"^7.0.0"}
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\.env.example

```example
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/happyfit
JWT_SECRET=replace-with-a-random-secret-at-least-32-characters
NODE_ENV=development
PORT=3000
HOST=127.0.0.1

```

## 📄 C:\Users\Саня\Desktop\упглеб\.gitignore

```text
node_modules/
.npm-cache/
.env
public/uploads/*
!public/uploads/.gitkeep
test-results/
*.log
.local-postgres/

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\db\schema.sql

```sql
CREATE TABLE IF NOT EXISTS users (
 id SERIAL PRIMARY KEY, email VARCHAR(255) UNIQUE NOT NULL, username VARCHAR(60) NOT NULL,
 password_hash VARCHAR(255) NOT NULL, role VARCHAR(20) NOT NULL DEFAULT 'user' CHECK(role IN ('user','admin')),
 avatar_url TEXT, goal VARCHAR(40) CHECK(goal IN ('muscle','fatloss','endurance','strength')),
 body_weight NUMERIC(5,2) CHECK(body_weight BETWEEN 20 AND 500), height_cm NUMERIC(5,2) CHECK(height_cm BETWEEN 80 AND 250),
 birth_year SMALLINT CHECK(birth_year BETWEEN 1900 AND 2100), created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE TABLE IF NOT EXISTS sessions (
 id SERIAL PRIMARY KEY, user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
 token_hash VARCHAR(64) UNIQUE NOT NULL, user_agent TEXT, ip VARCHAR(45), expires_at TIMESTAMPTZ NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_sessions_user ON sessions(user_id);
CREATE TABLE IF NOT EXISTS muscle_groups (id SERIAL PRIMARY KEY, slug VARCHAR(40) UNIQUE NOT NULL, name VARCHAR(60) NOT NULL);
CREATE TABLE IF NOT EXISTS equipment (id SERIAL PRIMARY KEY, slug VARCHAR(40) UNIQUE NOT NULL, name VARCHAR(60) NOT NULL);
CREATE TABLE IF NOT EXISTS exercises (
 id SERIAL PRIMARY KEY, slug VARCHAR(120) UNIQUE NOT NULL, title VARCHAR(150) NOT NULL, description TEXT NOT NULL, technique TEXT,
 vk_video_url TEXT NOT NULL, thumbnail_url TEXT, difficulty VARCHAR(20) NOT NULL CHECK(difficulty IN ('beginner','intermediate','advanced')),
 duration_sec INTEGER CHECK(duration_sec BETWEEN 1 AND 3600), is_published BOOLEAN NOT NULL DEFAULT TRUE,
 created_by INTEGER REFERENCES users(id) ON DELETE SET NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_exercises_difficulty ON exercises(difficulty);
CREATE INDEX IF NOT EXISTS idx_exercises_created_by ON exercises(created_by);
CREATE TABLE IF NOT EXISTS exercise_muscles (
 exercise_id INTEGER NOT NULL REFERENCES exercises(id) ON DELETE CASCADE, muscle_group_id INTEGER NOT NULL REFERENCES muscle_groups(id) ON DELETE RESTRICT,
 is_primary BOOLEAN NOT NULL DEFAULT FALSE, PRIMARY KEY(exercise_id,muscle_group_id)
);
CREATE INDEX IF NOT EXISTS idx_em_muscle ON exercise_muscles(muscle_group_id);
CREATE TABLE IF NOT EXISTS exercise_equipment (
 exercise_id INTEGER NOT NULL REFERENCES exercises(id) ON DELETE CASCADE, equipment_id INTEGER NOT NULL REFERENCES equipment(id) ON DELETE RESTRICT,
 PRIMARY KEY(exercise_id,equipment_id)
);
CREATE INDEX IF NOT EXISTS idx_ee_equipment ON exercise_equipment(equipment_id);
CREATE TABLE IF NOT EXISTS workouts (
 id SERIAL PRIMARY KEY, user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE, title VARCHAR(120) NOT NULL,
 performed_at DATE NOT NULL DEFAULT CURRENT_DATE, duration_min INTEGER CHECK(duration_min BETWEEN 0 AND 1440), notes TEXT, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_workouts_user_date ON workouts(user_id,performed_at DESC);
CREATE TABLE IF NOT EXISTS workout_exercises (
 id SERIAL PRIMARY KEY, workout_id INTEGER NOT NULL REFERENCES workouts(id) ON DELETE CASCADE,
 exercise_id INTEGER NOT NULL REFERENCES exercises(id) ON DELETE RESTRICT, position SMALLINT NOT NULL, notes TEXT, UNIQUE(workout_id,position)
);
CREATE INDEX IF NOT EXISTS idx_we_exercise ON workout_exercises(exercise_id);
CREATE TABLE IF NOT EXISTS sets (
 id SERIAL PRIMARY KEY, workout_exercise_id INTEGER NOT NULL REFERENCES workout_exercises(id) ON DELETE CASCADE,
 set_number SMALLINT NOT NULL, weight_kg NUMERIC(6,2) CHECK(weight_kg BETWEEN 0 AND 9999), reps SMALLINT CHECK(reps BETWEEN 1 AND 1000),
 rpe SMALLINT CHECK(rpe BETWEEN 1 AND 10), is_warmup BOOLEAN NOT NULL DEFAULT FALSE, UNIQUE(workout_exercise_id,set_number)
);
CREATE TABLE IF NOT EXISTS favorites (
 user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE, exercise_id INTEGER NOT NULL REFERENCES exercises(id) ON DELETE CASCADE,
 created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), PRIMARY KEY(user_id,exercise_id)
);
CREATE INDEX IF NOT EXISTS idx_fav_exercise ON favorites(exercise_id);
CREATE TABLE IF NOT EXISTS personal_records (
 user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE, exercise_id INTEGER NOT NULL REFERENCES exercises(id) ON DELETE CASCADE,
 best_weight NUMERIC(6,2), best_1rm NUMERIC(7,2), achieved_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), PRIMARY KEY(user_id,exercise_id)
);
CREATE INDEX IF NOT EXISTS idx_pr_exercise ON personal_records(exercise_id);

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\app.js

```js
import express from 'express';
import cookieParser from 'cookie-parser';
import crypto from 'node:crypto';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { auth,requireAdmin } from './middleware/auth.js';
import { rateLimiter } from './middleware/rateLimiter.js';
import { errorHandler } from './middleware/errorHandler.js';
import { HttpError } from './utils/errors.js';
import authRoutes from './routes/auth.routes.js';
import metaRoutes from './routes/meta.routes.js';
import exerciseRoutes from './routes/exercises.routes.js';
import workoutRoutes from './routes/workouts.routes.js';
import progressRoutes from './routes/progress.routes.js';
import profileRoutes from './routes/profile.routes.js';
import adminRoutes from './routes/admin.routes.js';
export const app=express();
const root=path.resolve(path.dirname(fileURLToPath(import.meta.url)),'../public');
app.disable('x-powered-by');
app.use((req,res,next)=>{
 res.set({
  'Content-Security-Policy':"default-src 'self'; script-src 'self'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: blob: https://images.unsplash.com; frame-src https://vk.com https://vkvideo.ru; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'self'",
  'X-Content-Type-Options':'nosniff','Referrer-Policy':'strict-origin-when-cross-origin','X-Frame-Options':'SAMEORIGIN',
  'Permissions-Policy':'camera=(), microphone=(), geolocation=()'
 });
 if(req.path.startsWith('/api/')) res.set('Cache-Control','no-store');
 next();
});
app.use(express.json({limit:'200kb'}),cookieParser());
app.use((req,res,next)=>{
 if(req.is('application/json') && (req.body===null || typeof req.body!=='object' || Array.isArray(req.body))) return next(new HttpError(422,'Ожидается JSON-объект'));
 next();
});
app.use((req,res,next)=>{
 if(!req.cookies.csrf_token) res.cookie('csrf_token',crypto.randomBytes(32).toString('hex'),{sameSite:'strict',secure:process.env.NODE_ENV==='production',path:'/'});
 if(!['GET','HEAD','OPTIONS'].includes(req.method) && req.get('sec-fetch-site')==='cross-site') return next(new HttpError(403,'Запрос с другого сайта запрещён'));
 if(!['GET','HEAD','OPTIONS'].includes(req.method) && req.get('origin')) {
  try {if(new URL(req.get('origin')).host!==req.get('host')) return next(new HttpError(403,'Недопустимый источник запроса'));} catch {return next(new HttpError(403,'Недопустимый источник запроса'));}
 }
 next();
});
app.use('/api',rateLimiter('global',100,900000));
app.get('/api/health',(req,res)=>res.json({ok:true,name:'HappyFit'}));
app.use('/api/auth',authRoutes);app.use('/api/meta',metaRoutes);app.use('/api/exercises',exerciseRoutes);
app.use('/api/workouts',workoutRoutes);app.use('/api/progress',progressRoutes);app.use('/api/profile',profileRoutes);app.use('/api/admin',adminRoutes);
app.use('/admin',auth,requireAdmin);
app.use(express.static(root,{index:'index.html',dotfiles:'deny'}));
app.use((req,res,next)=>next(new HttpError(404,'Страница не найдена')));
app.use(errorHandler);

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\controllers\auth.js

```js
import crypto from 'node:crypto';
import bcrypt from 'bcryptjs';
import { query, transaction } from '../db/pool.js';
import { fail } from '../utils/errors.js';
import { validateAuth } from '../middleware/validator.js';
import { hashToken, cookieOptions, accessCookie, publicUser } from '../middleware/auth.js';
async function session(req,res,user) {
  const token=crypto.randomBytes(48).toString('hex');
  const s=(await query("INSERT INTO sessions(user_id,token_hash,user_agent,ip,expires_at) VALUES($1,$2,$3,$4,NOW()+INTERVAL '7 days') RETURNING id",[user.id,hashToken(token),req.get('user-agent')?.slice(0,500),req.ip])).rows[0];
  accessCookie(res,user,s.id); res.cookie('refresh_token',token,{...cookieOptions,maxAge:604800000});
}
export async function register(req,res) {
  validateAuth(req.body,true);
  const {email,username,password}=req.body;
  const passwordHash=await bcrypt.hash(password,12);
  const user=(await query('INSERT INTO users(email,username,password_hash) VALUES($1,$2,$3) RETURNING *',[email.trim().toLowerCase(),username.trim(),passwordHash])).rows[0];
  await session(req,res,user); res.status(201).json(publicUser(user));
}
const dummyHash=bcrypt.hashSync('invalid-password-for-timing',12);
export async function login(req,res) {
  validateAuth(req.body);
  const user=(await query('SELECT * FROM users WHERE email=$1',[req.body.email.trim().toLowerCase()])).rows[0];
  const valid=await bcrypt.compare(req.body.password,user?.password_hash || dummyHash);
  if(!user || !valid) fail(401,'Неверный email или пароль',{password:'Проверьте email и пароль'});
  await session(req,res,user); res.json(publicUser(user));
}
export async function refresh(req,res) {
  const old=req.cookies.refresh_token;
  if(!old || !/^[a-f0-9]{96}$/.test(old)) fail(401,'Войдите в аккаунт снова');
  const token=crypto.randomBytes(48).toString('hex');
  const result=await transaction(async client=>{
    const s=(await client.query('SELECT * FROM sessions WHERE token_hash=$1 AND expires_at>NOW() FOR UPDATE',[hashToken(old)])).rows[0];
    if(!s) fail(401,'Сессия завершена');
    const user=(await client.query('SELECT * FROM users WHERE id=$1',[s.user_id])).rows[0];
    await client.query('UPDATE sessions SET token_hash=$1 WHERE id=$2',[hashToken(token),s.id]);
    return {user,s};
  });
  accessCookie(res,result.user,result.s.id);
  res.cookie('refresh_token',token,{...cookieOptions,maxAge:Math.max(0,new Date(result.s.expires_at)-Date.now())});
  res.json(publicUser(result.user));
}
export async function logout(req,res) {
  if(req.cookies.refresh_token) await query('DELETE FROM sessions WHERE token_hash=$1',[hashToken(req.cookies.refresh_token)]);
  res.clearCookie('access_token',cookieOptions);res.clearCookie('refresh_token',cookieOptions);res.json({ok:true});
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\db\pool.js

```js
import 'dotenv/config';
import pg from 'pg';
export const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL || 'postgresql://postgres:postgres@localhost:5432/happyfit', max: 10 });
pool.on('error', error => console.error('PostgreSQL:', error.message));
export const query = (sql, params = []) => pool.query(sql, params);
export async function transaction(callback) {
  const client = await pool.connect();
  try { await client.query('BEGIN'); const result = await callback(client); await client.query('COMMIT'); return result; }
  catch (error) { await client.query('ROLLBACK'); throw error; }
  finally { client.release(); }
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\db\setup.js

```js
import 'dotenv/config';
import fs from 'node:fs/promises';
import crypto from 'node:crypto';
import pg from 'pg';
if(!process.env.DATABASE_URL) {
 const content=`DATABASE_URL=postgresql://postgres:postgres@localhost:5432/happyfit\nJWT_SECRET=${crypto.randomBytes(48).toString('hex')}\nNODE_ENV=development\nPORT=3000\nHOST=127.0.0.1\n`;
 try {await fs.writeFile('.env',content,{flag:'wx'});console.log('Создан локальный .env. При необходимости измените DATABASE_URL.');} catch(error) {if(error.code!=='EEXIST') throw error;}
 const dotenv=await import('dotenv');dotenv.config();
}
const url=new URL(process.env.DATABASE_URL);
if(!/^happyfit(?:_[a-z0-9]+)?$/.test(url.pathname.slice(1))) throw new Error('Для db:setup используйте отдельную базу happyfit или happyfit_<суффикс>.');
const adminUrl=new URL(url);adminUrl.pathname='/postgres';
const admin=new pg.Client({connectionString:adminUrl.href});
const client=new pg.Client({connectionString:url.href});
try {
 await admin.connect();
 const name=url.pathname.slice(1);
 const exists=await admin.query('SELECT 1 FROM pg_database WHERE datname=$1',[name]);
 if(!exists.rowCount) await admin.query(`CREATE DATABASE "${name}"`);
 await client.connect();await client.query('BEGIN');
 if(process.argv.includes('--reset')) {
  if(!process.argv.includes('--confirm')) throw new Error('Сброс удалит данные. Повторите: npm run db:reset -- --confirm');
  await client.query('DROP TABLE IF EXISTS personal_records,favorites,sets,workout_exercises,workouts,exercise_equipment,exercise_muscles,exercises,equipment,muscle_groups,sessions,users CASCADE');
 }
 await client.query(await fs.readFile(new URL('./schema.sql',import.meta.url),'utf8'));await client.query('COMMIT');console.log('Схема HappyFit готова.');
} catch(error){await client.query('ROLLBACK').catch(()=>{});console.error(error.message);process.exitCode=1;}
finally{await client.end().catch(()=>{});await admin.end().catch(()=>{});}
if(!process.exitCode) await import('./seed.js');

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\index.js

```js
import 'dotenv/config';
import { app } from './app.js';
import { pool } from './db/pool.js';
import { secret } from './middleware/auth.js';
secret();
try {await pool.query('SELECT 1 FROM users LIMIT 1');}
catch(error) {console.error('Не удалось подключиться к готовой БД. Проверьте .env и выполните npm run db:setup.\n'+error.message);process.exit(1);}
const server=app.listen(Number(process.env.PORT)||3000,process.env.HOST||'127.0.0.1',()=>console.log(`HappyFit → http://localhost:${process.env.PORT||3000}`));
server.on('error',error=>{console.error(error.code==='EADDRINUSE'?'Порт занят. Измените PORT в .env (например, на 3001).':error.message);pool.end().finally(()=>process.exit(1));});
for(const signal of ['SIGINT','SIGTERM']) process.on(signal,()=>server.close(async()=>{await pool.end();process.exit(0);}));

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\middleware\auth.js

```js
import jwt from 'jsonwebtoken';
import crypto from 'node:crypto';
import { query } from '../db/pool.js';
import { HttpError, wrap } from '../utils/errors.js';
export const secret = () => {
  if (!process.env.JWT_SECRET || process.env.JWT_SECRET.length < 32) throw new Error('JWT_SECRET должен содержать минимум 32 символа. Заполните .env.');
  return process.env.JWT_SECRET;
};
export const publicUser = user => { const {password_hash, ...safe} = user; return safe; };
export const auth = wrap(async(req,res,next) => {
  let payload;
  try { payload = jwt.verify(req.cookies.access_token || '', secret(), {algorithms:['HS256'], issuer:'happyfit'}); } catch { throw new HttpError(401,'Войдите в аккаунт'); }
  const { rows } = await query('SELECT u.* FROM users u JOIN sessions s ON s.user_id=u.id WHERE u.id=$1 AND s.id=$2 AND s.expires_at>NOW()',[payload.sub,payload.sid]);
  if (!rows[0]) throw new HttpError(401,'Сессия завершена');
  req.user = publicUser(rows[0]); next();
});
export const optionalAuth = (req,res,next) => req.cookies.access_token ? auth(req,res,error => error?.status === 401 ? next() : next(error)) : next();
export const requireAdmin = (req,res,next) => req.user?.role === 'admin' ? next() : next(new HttpError(403,'Здесь только для администраторов'));
export const csrf = (req,res,next) => {
  const a = Buffer.from(req.cookies.csrf_token || ''); const b = Buffer.from(req.get('X-CSRF-Token') || '');
  if (a.length < 32 || a.length !== b.length || !crypto.timingSafeEqual(a,b)) return next(new HttpError(403,'Обновите страницу и повторите действие'));
  next();
};
export const cookieOptions = {httpOnly:true,sameSite:'strict',secure:process.env.NODE_ENV === 'production',path:'/'};
export function accessCookie(res,user,sessionId) { res.cookie('access_token',jwt.sign({sid:sessionId},secret(),{subject:String(user.id),expiresIn:'15m',algorithm:'HS256',issuer:'happyfit'}),{...cookieOptions,maxAge:900000}); }
export const hashToken = value => crypto.createHash('sha256').update(value).digest('hex');

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\middleware\errorHandler.js

```js
import path from 'node:path';
export function errorHandler(error,req,res,next) {
  if (res.headersSent) return next(error);
  let status = error.status || 500;
  let message = error.message;
  if (error.code === '23505') {status=409;message='Такой email или slug уже существует';}
  if (error.code === '23503') {status=409;message='Запись используется или связанный объект не существует';}
  if (error.code === '22P02' || error.code === '22007' || error.code === '22008' || error.code === '23514') {status=422;message='Некорректные значения полей';}
  if (error.code === 'LIMIT_FILE_SIZE') {status=422;message='Максимальный размер изображения — 2 МБ';}
  if (status >= 500) { console.error(error); message='Сервер временно недоступен. Попробуйте позже.'; }
  if (req.path.startsWith('/api/')) return res.status(status).json({error:{code:error.code || `HTTP_${status}`,message, ...(error.fields ? {fields:error.fields} : {})}});
  if (status === 401) return res.redirect('/login.html?next='+encodeURIComponent(req.originalUrl));
  res.status(status).sendFile(path.resolve('public',status === 403 ? '403.html' : status === 404 ? '404.html' : '500.html'));
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\middleware\rateLimiter.js

```js
import { HttpError } from '../utils/errors.js';
const buckets = new Map();
const timer = setInterval(() => { for (const [key, b] of buckets) if (b.reset < Date.now()) buckets.delete(key); }, 60000); timer.unref();
export const rateLimiter = (prefix, max, windowMs, withEmail = false) => (req, res, next) => {
  const key = `${prefix}:${req.ip}:${withEmail ? String(req.body.email || '').toLowerCase() : ''}`;
  let b = buckets.get(key);
  if (!b || b.reset < Date.now()) { b = { count:0, reset:Date.now()+windowMs }; buckets.set(key,b); }
  if (++b.count > max) { res.set('Retry-After', String(Math.ceil((b.reset-Date.now())/1000))); return next(new HttpError(429,'Слишком много запросов. Попробуйте позже.')); }
  next();
};

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\middleware\validator.js

```js
import { fail } from '../utils/errors.js';
export const validPassword = value => typeof value === 'string' && value.length >= 8 && Buffer.byteLength(value) <= 72 && /[a-zа-яё]/i.test(value) && /\d/.test(value);
export function validate(fields) { if (Object.keys(fields).length) fail(422, 'Проверьте поля формы', fields); }
export const integer = (value, min, max) => value !== '' && Number.isInteger(Number(value)) && Number(value) >= min && Number(value) <= max;
export const text = (value, min, max) => typeof value === 'string' && value.trim().length >= min && value.length <= max;
export function validateAuth(body, register = false) {
  const errors = {};
  if (!text(body.email, 3, 255) || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(body.email)) errors.email = 'Введите корректный email';
  if (!text(body.password, 1, 72)) errors.password = 'Введите пароль (до 72 байт)';
  if (register && !validPassword(body.password)) errors.password = 'От 8 символов, буква и цифра; максимум 72 байта';
  if (register && !text(body.username, 3, 60)) errors.username = 'Имя должно содержать 3–60 символов';
  validate(errors);
}
export function validateWorkout(body) {
  const e = {};
  if (!text(body.title, 3, 120)) e.title = 'От 3 до 120 символов';
  const today = new Date().toLocaleDateString('en-CA', {timeZone:'Asia/Yekaterinburg'});
  const date = String(body.performed_at || '');
  if (!/^\d{4}-\d{2}-\d{2}$/.test(date) || Number.isNaN(Date.parse(date)) || new Date(`${date}T00:00:00Z`).toISOString().slice(0,10) !== date || date > today) e.performed_at = 'Укажите существующую дату не позднее сегодня';
  if (body.duration_min != null && body.duration_min !== '' && !integer(body.duration_min, 0, 1440)) e.duration_min = 'От 0 до 1440 минут';
  if (body.notes != null && !text(body.notes, 0, 4000)) e.notes = 'До 4000 символов';
  if (!Array.isArray(body.exercises) || body.exercises.length < 1 || body.exercises.length > 40) e.exercises = 'Добавьте от 1 до 40 упражнений';
  else body.exercises.forEach((ex, i) => {
    if (!ex || !integer(ex.exercise_id, 1, 2147483647)) e[`exercises.${i}.exercise_id`] = 'Выберите упражнение';
    if (!Array.isArray(ex?.sets) || !ex.sets.length || ex.sets.length > 30) e[`exercises.${i}.sets`] = 'Добавьте от 1 до 30 подходов';
    else ex.sets.forEach((s, j) => {
      const key = `exercises.${i}.sets.${j}`;
      if (!s || s.weight_kg === '' || !Number.isFinite(Number(s.weight_kg)) || Number(s.weight_kg) < 0 || Number(s.weight_kg) > 9999) e[`${key}.weight_kg`] = 'Вес от 0 до 9999 кг';
      if (!integer(s?.reps, 1, 1000)) e[`${key}.reps`] = 'От 1 до 1000 повторов';
      if (s?.rpe != null && s.rpe !== '' && !integer(s.rpe, 1, 10)) e[`${key}.rpe`] = 'RPE от 1 до 10';
      if (s?.is_warmup != null && typeof s.is_warmup !== 'boolean') e[`${key}.is_warmup`] = 'Ожидается логическое значение';
    });
  });
  validate(e);
}
export function safeVideo(value) {
  try { const u = new URL(value); return u.protocol === 'https:' && ['vk.com','vkvideo.ru'].includes(u.hostname) && u.pathname === '/video_ext.php' && /^-?\d+$/.test(u.searchParams.get('oid')) && /^\d+$/.test(u.searchParams.get('id')); } catch { return false; }
}
export function safeImage(value) {
  if (!value) return true;
  try { const u = new URL(value, 'http://local'); return value.startsWith('/assets/') || (u.protocol === 'https:' && u.hostname === 'images.unsplash.com'); } catch { return false; }
}
export function validateExercise(b) {
  const e = {};
  for (const [key,min,max] of [['title',3,150],['description',10,10000],['technique',10,10000]]) if (!text(b[key],min,max)) e[key] = `От ${min} до ${max} символов`;
  if (!/^[a-z0-9-]{3,120}$/.test(b.slug || '')) e.slug = 'Латинские буквы, цифры и дефис (3–120)';
  if (!['beginner','intermediate','advanced'].includes(b.difficulty)) e.difficulty = 'Выберите сложность';
  if (!safeVideo(b.vk_video_url)) e.vk_video_url = 'Нужен HTTPS embed URL VK с oid и id';
  if (!safeImage(b.thumbnail_url)) e.thumbnail_url = 'Изображение из /assets/ или images.unsplash.com';
  if (b.duration_sec != null && b.duration_sec !== '' && !integer(b.duration_sec,1,3600)) e.duration_sec = 'От 1 до 3600 секунд';
  if (typeof b.is_published !== 'boolean') e.is_published = 'Выберите статус';
  for (const key of ['muscles','equipment']) if (!Array.isArray(b[key]) || !b[key].length || b[key].length > 16 || b[key].some(x=>!integer(typeof x === 'object' ? x?.id : x,1,2147483647))) e[key] = 'Выберите элементы справочника';
  validate(e);
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\admin.routes.js

```js
import { Router } from 'express';
import { auth,requireAdmin,csrf } from '../middleware/auth.js';
import { validateExercise,validate,text,integer } from '../middleware/validator.js';
import { query,transaction } from '../db/pool.js';
import { wrap,fail } from '../utils/errors.js';
import { listExercises,exerciseSelect,writeExercise } from '../services/exercises.js';
const router=Router();router.use(auth,requireAdmin);router.use((req,res,next)=>['GET','HEAD'].includes(req.method)?next():csrf(req,res,next));
router.get('/stats',wrap(async(req,res)=>{
 const [totals,registrations,top,recent]=await Promise.all([
  query('SELECT (SELECT count(*) FROM users)::int users,(SELECT count(*) FROM exercises)::int exercises,count(*)::int workouts,round(avg(duration_min)) average_duration FROM workouts'),
  query("SELECT d::date AS day,count(u.id)::int count FROM generate_series(CURRENT_DATE-29,CURRENT_DATE,'1 day') d LEFT JOIN users u ON u.created_at::date=d::date GROUP BY d ORDER BY d"),
  query('SELECT e.id,e.title,count(we.id)::int count FROM exercises e JOIN workout_exercises we ON we.exercise_id=e.id GROUP BY e.id ORDER BY count DESC LIMIT 5'),
  query('SELECT w.id,w.title,w.performed_at,u.username FROM workouts w JOIN users u ON u.id=w.user_id ORDER BY w.created_at DESC,w.id DESC LIMIT 8')
 ]);res.json({...totals.rows[0],registrations:registrations.rows,top:top.rows,recent:recent.rows});
}));
router.get('/exercises',wrap(async(req,res)=>res.json(await listExercises(req.query,true))));
router.get('/exercises/:id',wrap(async(req,res)=>{const row=(await query(`${exerciseSelect} FROM exercises e WHERE e.id=$1`,[req.params.id])).rows[0];if(!row) fail(404,'Не найдено');res.json(row);}));
router.post('/exercises',wrap(async(req,res)=>{validateExercise(req.body);res.status(201).json(await transaction(c=>writeExercise(c,req.body,req.user.id)));}));
router.put('/exercises/:id',wrap(async(req,res)=>{validateExercise(req.body);res.json(await transaction(c=>writeExercise(c,req.body,req.user.id,req.params.id)));}));
router.delete('/exercises/:id',wrap(async(req,res)=>{const result=await query('DELETE FROM exercises WHERE id=$1',[req.params.id]);if(!result.rowCount) fail(404,'Не найдено');res.json({ok:true});}));
for(const [name,table,relation,key] of [['muscles','muscle_groups','exercise_muscles','muscle_group_id'],['equipment','equipment','exercise_equipment','equipment_id']]) {
 router.get('/'+name,wrap(async(req,res)=>res.json((await query(`SELECT * FROM ${table} ORDER BY id`)).rows)));
 const write=wrap(async(req,res)=>{
  const b=req.body,e={};if(!text(b.name,2,60)) e.name='От 2 до 60 символов';if(!/^[a-z0-9-]{2,40}$/.test(b.slug||'')) e.slug='Латиница, цифры и дефисы (2–40)';validate(e);
  const row=req.params.id?(await query(`UPDATE ${table} SET name=$1,slug=$2 WHERE id=$3 RETURNING *`,[b.name.trim(),b.slug,req.params.id])).rows[0]:(await query(`INSERT INTO ${table}(name,slug) VALUES($1,$2) RETURNING *`,[b.name.trim(),b.slug])).rows[0];
  if(!row) fail(404,'Не найдено');res.status(req.params.id?200:201).json(row);
 });
 router.post('/'+name,write);router.put('/'+name+'/:id',write);
 router.delete('/'+name+'/:id',wrap(async(req,res)=>{
  await transaction(async c=>{const row=await c.query(`SELECT id FROM ${table} WHERE id=$1 FOR UPDATE`,[req.params.id]);if(!row.rowCount) fail(404,'Не найдено');const count=Number((await c.query(`SELECT count(*) FROM ${relation} WHERE ${key}=$1`,[req.params.id])).rows[0].count);if(count) fail(409,`Нельзя удалить: используется в ${count} упражнениях`);await c.query(`DELETE FROM ${table} WHERE id=$1`,[req.params.id]);});res.json({ok:true});
 }));
}
router.get('/users',wrap(async(req,res)=>{
 const page=integer(req.query.page,1,100000)?Number(req.query.page):1,limit=12;
 const params=['%'+String(req.query.q||'').slice(0,255)+'%',req.query.role||null];
 const where='WHERE (u.email ILIKE $1 OR u.username ILIKE $1) AND ($2::text IS NULL OR u.role=$2)';
 const total=Number((await query(`SELECT count(*) FROM users u ${where}`,params)).rows[0].count);
 const items=(await query(`SELECT u.id,u.username,u.email,u.role,u.created_at,(SELECT count(*)::int FROM workouts w WHERE w.user_id=u.id) workout_count FROM users u ${where} ORDER BY u.id LIMIT $3 OFFSET $4`,[...params,limit,(page-1)*limit])).rows;
 res.json({items,pagination:{page,pages:Math.ceil(total/limit),total,limit}});
}));
router.patch('/users/:id/role',wrap(async(req,res)=>{
 if(Number(req.params.id)===req.user.id) fail(409,'Нельзя изменить собственную роль');
 if(!['user','admin'].includes(req.body.role)) fail(422,'Неизвестная роль');
 const row=(await query('UPDATE users SET role=$1,updated_at=NOW() WHERE id=$2 RETURNING id,role',[req.body.role,req.params.id])).rows[0];if(!row) fail(404,'Пользователь не найден');res.json(row);
}));
router.delete('/users/:id',wrap(async(req,res)=>{
 if(Number(req.params.id)===req.user.id) fail(409,'Нельзя удалить себя');
 const result=await query('DELETE FROM users WHERE id=$1',[req.params.id]);if(!result.rowCount) fail(404,'Пользователь не найден');res.json({ok:true});
}));
router.get('/workouts',wrap(async(req,res)=>res.json((await query('SELECT w.*,u.username FROM workouts w JOIN users u ON u.id=w.user_id ORDER BY w.performed_at DESC LIMIT 50')).rows)));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\auth.routes.js

```js
import { Router } from 'express';
import { wrap } from '../utils/errors.js';
import { auth } from '../middleware/auth.js';
import { rateLimiter } from '../middleware/rateLimiter.js';
import * as controller from '../controllers/auth.js';
const router=Router();
router.post('/register',rateLimiter('register',3,3600000),wrap(controller.register));
router.post('/login',rateLimiter('login',5,900000,true),wrap(controller.login));
router.post('/refresh',wrap(controller.refresh));router.post('/logout',wrap(controller.logout));
router.get('/me',auth,(req,res)=>res.json(req.user));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\exercises.routes.js

```js
import { Router } from 'express';
import { query } from '../db/pool.js';
import { wrap, fail } from '../utils/errors.js';
import { auth, optionalAuth } from '../middleware/auth.js';
import { getExercise,listExercises } from '../services/exercises.js';
const router=Router();
router.get('/',optionalAuth,wrap(async(req,res)=>res.json(await listExercises(req.query,false,req.user?.id))));
router.get('/:slug',optionalAuth,wrap(async(req,res)=>res.json(await getExercise(req.params.slug,req.user?.id))));
router.post('/:id/favorite',auth,wrap(async(req,res)=>{
  const e=await query('SELECT id FROM exercises WHERE id=$1 AND is_published',[req.params.id]);if(!e.rowCount) fail(404,'Упражнение не найдено');
  await query('INSERT INTO favorites(user_id,exercise_id) VALUES($1,$2) ON CONFLICT DO NOTHING',[req.user.id,req.params.id]);res.json({ok:true});
}));
router.delete('/:id/favorite',auth,wrap(async(req,res)=>{await query('DELETE FROM favorites WHERE user_id=$1 AND exercise_id=$2',[req.user.id,req.params.id]);res.json({ok:true});}));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\meta.routes.js

```js
import { Router } from 'express';
import { query } from '../db/pool.js';
import { wrap } from '../utils/errors.js';
const router=Router();
router.get('/muscles',wrap(async(req,res)=>res.json((await query('SELECT * FROM muscle_groups ORDER BY id')).rows)));
router.get('/equipment',wrap(async(req,res)=>res.json((await query('SELECT * FROM equipment ORDER BY id')).rows)));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\profile.routes.js

```js
import { Router } from 'express';
import fs from 'node:fs/promises';
import path from 'node:path';
import crypto from 'node:crypto';
import multer from 'multer';
import bcrypt from 'bcryptjs';
import { auth,csrf,cookieOptions,publicUser } from '../middleware/auth.js';
import { validate,text,integer,validPassword } from '../middleware/validator.js';
import { query,transaction } from '../db/pool.js';
import { wrap,fail } from '../utils/errors.js';
const router=Router();router.use(auth);
router.get('/',(req,res)=>res.json(req.user));
router.put('/',wrap(async(req,res)=>{
  const b=req.body,e={};
  if(!text(b.username,3,60)) e.username='От 3 до 60 символов';
  if(b.goal && !['muscle','fatloss','endurance','strength'].includes(b.goal)) e.goal='Выберите цель';
  for(const [key,min,max] of [['body_weight',20,500],['height_cm',80,250],['birth_year',1900,new Date().getFullYear()-10]]) if(b[key]!=null && b[key]!=='' && (!Number.isFinite(Number(b[key])) || Number(b[key])<min || Number(b[key])>max || key==='birth_year' && !integer(b[key],min,max))) e[key]=`Значение от ${min} до ${max}`;
  validate(e);
  const row=(await query('UPDATE users SET username=$1,goal=$2,body_weight=$3,height_cm=$4,birth_year=$5,updated_at=NOW() WHERE id=$6 RETURNING *',[b.username.trim(),b.goal||null,b.body_weight||null,b.height_cm||null,b.birth_year||null,req.user.id])).rows[0];res.json(publicUser(row));
}));
router.put('/password',csrf,wrap(async(req,res)=>{
  const e={};if(!validPassword(req.body.new_password)) e.new_password='От 8 символов, буква и цифра; максимум 72 байта';
  if(!text(req.body.current_password,1,72)) e.current_password='Введите текущий пароль';validate(e);
  const user=(await query('SELECT password_hash FROM users WHERE id=$1',[req.user.id])).rows[0];
  if(!await bcrypt.compare(req.body.current_password,user.password_hash)) fail(422,'Текущий пароль неверен',{current_password:'Неверный пароль'});
  const hash=await bcrypt.hash(req.body.new_password,12);
  await transaction(async client=>{await client.query('UPDATE users SET password_hash=$1,updated_at=NOW() WHERE id=$2',[hash,req.user.id]);await client.query('DELETE FROM sessions WHERE user_id=$1',[req.user.id]);});
  res.clearCookie('access_token',cookieOptions);res.clearCookie('refresh_token',cookieOptions);res.json({ok:true});
}));
const upload=multer({storage:multer.memoryStorage(),limits:{fileSize:2*1024*1024,files:1,fields:0}});
router.post('/avatar',upload.single('avatar'),wrap(async(req,res)=>{
  const f=req.file;if(!f) fail(422,'Выберите изображение',{avatar:'Изображение обязательно'});
  const b=f.buffer;
  const type=b.length>=8 && b.subarray(0,8).equals(Buffer.from([137,80,78,71,13,10,26,10]))?'png':b.length>=3 && b[0]===255 && b[1]===216 && b[2]===255?'jpg':b.length>=12 && b.toString('ascii',0,4)==='RIFF' && b.toString('ascii',8,12)==='WEBP'?'webp':null;
  const mime={png:'image/png',jpg:'image/jpeg',webp:'image/webp'};
  if(!type || f.mimetype!==mime[type]) fail(422,'Разрешены только настоящие JPG, PNG и WebP',{avatar:'Неверный формат'});
  await fs.mkdir(path.resolve('public/uploads'),{recursive:true});
  const url=`/uploads/${crypto.randomUUID()}.${type}`;
  await fs.writeFile(path.resolve('public'+url),b,{flag:'wx'});
  try {await query('UPDATE users SET avatar_url=$1,updated_at=NOW() WHERE id=$2',[url,req.user.id]);}
  catch(error){await fs.unlink(path.resolve('public'+url));throw error;}
  const old=req.user.avatar_url;
  if(old && /^\/uploads\/[a-f0-9-]+\.(png|jpg|webp)$/.test(old)) await fs.unlink(path.resolve('public'+old)).catch(()=>{});
  res.json({avatar_url:url});
}));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\progress.routes.js

```js
import { Router } from 'express';
import { auth } from '../middleware/auth.js';
import { query } from '../db/pool.js';
import { wrap } from '../utils/errors.js';
const router=Router();router.use(auth);
router.get('/summary',wrap(async(req,res)=>{
  const id=req.user.id;
  const [weekly,totals,dates,favorite]=await Promise.all([
    query(`WITH weeks AS (SELECT generate_series(date_trunc('week',CURRENT_DATE)-INTERVAL '11 weeks',date_trunc('week',CURRENT_DATE),'1 week') week), volumes AS (
      SELECT date_trunc('week',w.performed_at) week,SUM(s.weight_kg*s.reps) volume FROM workouts w JOIN workout_exercises we ON we.workout_id=w.id JOIN sets s ON s.workout_exercise_id=we.id WHERE w.user_id=$1 AND NOT s.is_warmup GROUP BY 1)
      SELECT weeks.week::date,COALESCE(volumes.volume,0) volume FROM weeks LEFT JOIN volumes USING(week) ORDER BY week`,[id]),
    query(`SELECT (SELECT count(*)::int FROM workouts WHERE user_id=$1) total_workouts,(SELECT count(*)::int FROM personal_records WHERE user_id=$1) records,
      COALESCE((SELECT sum(s.weight_kg*s.reps) FROM workouts w JOIN workout_exercises we ON we.workout_id=w.id JOIN sets s ON s.workout_exercise_id=we.id WHERE w.user_id=$1 AND NOT s.is_warmup AND w.performed_at>=date_trunc('month',CURRENT_DATE)),0) month_volume`,[id]),
    query('SELECT DISTINCT performed_at::text FROM workouts WHERE user_id=$1 ORDER BY performed_at DESC',[id]),
    query(`SELECT m.name,count(*) count FROM workouts w JOIN workout_exercises we ON we.workout_id=w.id JOIN exercise_muscles em ON em.exercise_id=we.exercise_id AND em.is_primary JOIN muscle_groups m ON m.id=em.muscle_group_id WHERE w.user_id=$1 GROUP BY m.id ORDER BY count DESC LIMIT 1`,[id])
  ]);
  const days=dates.rows.map(x=>x.performed_at);const today=new Date().toLocaleDateString('en-CA',{timeZone:'Asia/Yekaterinburg'});
  let cursor=new Date(today+'T12:00:00Z');let streak=0;
  if(!days.includes(today)) cursor.setUTCDate(cursor.getUTCDate()-1);
  while(days.includes(cursor.toISOString().slice(0,10))) {streak++;cursor.setUTCDate(cursor.getUTCDate()-1);}
  res.json({...totals.rows[0],streak,weekly:weekly.rows,dates:days,favorite_muscle:favorite.rows[0]?.name || null});
}));
router.get('/records',wrap(async(req,res)=>res.json((await query('SELECT pr.*,e.title,e.slug FROM personal_records pr JOIN exercises e ON e.id=pr.exercise_id WHERE pr.user_id=$1 ORDER BY pr.best_1rm DESC',[req.user.id])).rows)));
router.get('/exercise/:id',wrap(async(req,res)=>res.json((await query(`SELECT w.performed_at::text,max(s.weight_kg) weight,max(s.weight_kg*(1+s.reps/30.0)) one_rm,sum(s.weight_kg*s.reps) volume FROM workouts w JOIN workout_exercises we ON we.workout_id=w.id JOIN sets s ON s.workout_exercise_id=we.id WHERE w.user_id=$1 AND we.exercise_id=$2 AND NOT s.is_warmup GROUP BY w.performed_at ORDER BY w.performed_at`,[req.user.id,req.params.id])).rows)));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\routes\workouts.routes.js

```js
import { Router } from 'express';
import { auth } from '../middleware/auth.js';
import { validateWorkout } from '../middleware/validator.js';
import { wrap } from '../utils/errors.js';
import * as service from '../services/workouts.js';
const router=Router();router.use(auth);
router.get('/',wrap(async(req,res)=>res.json(await service.listWorkouts(req.user.id,req.query.from,req.query.to))));
router.get('/:id',wrap(async(req,res)=>res.json(await service.getWorkout(req.params.id,req.user.id))));
router.post('/',wrap(async(req,res)=>{validateWorkout(req.body);res.status(201).json(await service.writeWorkout(req.user.id,req.body));}));
router.put('/:id',wrap(async(req,res)=>{validateWorkout(req.body);res.json(await service.writeWorkout(req.user.id,req.body,req.params.id));}));
router.delete('/:id',wrap(async(req,res)=>{await service.deleteWorkout(req.params.id,req.user.id);res.json({ok:true});}));
router.post('/:id/duplicate',wrap(async(req,res)=>{const b=await service.getWorkout(req.params.id,req.user.id);b.performed_at=new Date().toLocaleDateString('en-CA',{timeZone:'Asia/Yekaterinburg'});b.title=(b.title+' · копия').slice(0,120);res.status(201).json(await service.writeWorkout(req.user.id,b));}));
export default router;

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\services\exercises.js

```js
import { query } from '../db/pool.js';
import { fail } from '../utils/errors.js';
import { integer } from '../middleware/validator.js';
export const exerciseSelect = `SELECT e.*,
 COALESCE((SELECT json_agg(json_build_object('id',m.id,'slug',m.slug,'name',m.name,'is_primary',em.is_primary) ORDER BY em.is_primary DESC,m.id) FROM exercise_muscles em JOIN muscle_groups m ON m.id=em.muscle_group_id WHERE em.exercise_id=e.id),'[]') AS muscles,
 COALESCE((SELECT json_agg(json_build_object('id',eq.id,'slug',eq.slug,'name',eq.name)) FROM exercise_equipment ee JOIN equipment eq ON eq.id=ee.equipment_id WHERE ee.exercise_id=e.id),'[]') AS equipment,
 (SELECT count(*)::int FROM workout_exercises we WHERE we.exercise_id=e.id) AS popularity`;
const arrayParam = value => Array.isArray(value) ? value.flatMap(x=>String(x).split(',')) : String(value || '').split(',').filter(Boolean);
export async function listExercises(filters, admin = false, userId = null) {
  const values = []; const clauses = admin ? [] : ['e.is_published=TRUE'];
  const param = value => {values.push(value);return `$${values.length}`;};
  if (filters.q) clauses.push(`e.title ILIKE ${param('%'+String(filters.q).slice(0,150)+'%')}`);
  for (const [key,table,ref] of [['muscles','exercise_muscles','muscle_group_id'],['equipment','exercise_equipment','equipment_id']]) {
    const arr = arrayParam(filters[key] || filters[key+'[]']);
    if (arr.length) clauses.push(`EXISTS(SELECT 1 FROM ${table} rel JOIN ${key === 'muscles' ? 'muscle_groups' : 'equipment'} d ON d.id=rel.${ref} WHERE rel.exercise_id=e.id AND d.slug=ANY(${param(arr)}::text[]))`);
  }
  const difficulty = arrayParam(filters.difficulty || filters['difficulty[]']);
  if (difficulty.length) clauses.push(`e.difficulty=ANY(${param(difficulty)}::text[])`);
  if (filters.favorites === 'true') {if (!userId) fail(401,'Войдите для просмотра избранного');clauses.push(`EXISTS(SELECT 1 FROM favorites f WHERE f.exercise_id=e.id AND f.user_id=${param(userId)})`);}
  const where = clauses.length ? 'WHERE '+clauses.join(' AND ') : '';
  const page = integer(filters.page,1,100000) ? Number(filters.page) : 1;
  const limit = integer(filters.limit,1,50) ? Number(filters.limit) : 12;
  const sort = {new:'e.created_at DESC,e.id DESC',popular:'popularity DESC,e.id',alpha:'e.title,e.id'}[filters.sort] || 'e.created_at DESC,e.id DESC';
  const total = Number((await query(`SELECT count(*) FROM exercises e ${where}`,values)).rows[0].count);
  const items = (await query(`${exerciseSelect} FROM exercises e ${where} ORDER BY ${sort} LIMIT ${param(limit)} OFFSET ${param((page-1)*limit)}`,values)).rows;
  return {items,pagination:{page,limit,total,pages:Math.ceil(total/limit)}};
}
export async function getExercise(slug, userId) {
  const field = /^\d+$/.test(slug) ? 'e.id' : 'e.slug';
  const item = (await query(`${exerciseSelect} FROM exercises e WHERE ${field}=$1 AND e.is_published=TRUE`,[slug])).rows[0];
  if (!item) fail(404,'Упражнение не найдено');
  item.is_favorite = userId ? (await query('SELECT 1 FROM favorites WHERE user_id=$1 AND exercise_id=$2',[userId,item.id])).rowCount > 0 : false;
  return item;
}
export async function writeExercise(client,b,userId,id) {
  const values=[b.slug,b.title.trim(),b.description,b.technique,b.vk_video_url,b.thumbnail_url || null,b.difficulty,b.duration_sec || null,b.is_published];
  let row;
  if (id) row=(await client.query('UPDATE exercises SET slug=$1,title=$2,description=$3,technique=$4,vk_video_url=$5,thumbnail_url=$6,difficulty=$7,duration_sec=$8,is_published=$9,updated_at=NOW() WHERE id=$10 RETURNING *',[...values,id])).rows[0];
  else row=(await client.query('INSERT INTO exercises(slug,title,description,technique,vk_video_url,thumbnail_url,difficulty,duration_sec,is_published,created_by) VALUES($1,$2,$3,$4,$5,$6,$7,$8,$9,$10) RETURNING *',[...values,userId])).rows[0];
  if (!row) fail(404,'Упражнение не найдено');
  await client.query('DELETE FROM exercise_muscles WHERE exercise_id=$1',[row.id]);
  await client.query('DELETE FROM exercise_equipment WHERE exercise_id=$1',[row.id]);
  for (const m of b.muscles) await client.query('INSERT INTO exercise_muscles VALUES($1,$2,$3) ON CONFLICT DO NOTHING',[row.id,typeof m==='object'?m.id:m,typeof m==='object'?!!m.is_primary:false]);
  for (const eq of b.equipment) await client.query('INSERT INTO exercise_equipment VALUES($1,$2) ON CONFLICT DO NOTHING',[row.id,eq]);
  return row;
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\services\workouts.js

```js
import { query, transaction } from '../db/pool.js';
import { fail } from '../utils/errors.js';
export async function records(client,userId) {
  await client.query('DELETE FROM personal_records WHERE user_id=$1',[userId]);
  await client.query(`INSERT INTO personal_records(user_id,exercise_id,best_weight,best_1rm,achieved_at)
    SELECT $1,exercise_id,max(weight_kg),max(one_rm),(array_agg(performed_at ORDER BY one_rm DESC,performed_at DESC))[1]::timestamptz
    FROM (SELECT we.exercise_id,s.weight_kg,s.weight_kg*(1+s.reps/30.0) one_rm,w.performed_at
    FROM workouts w JOIN workout_exercises we ON we.workout_id=w.id JOIN sets s ON s.workout_exercise_id=we.id
    WHERE w.user_id=$1 AND NOT s.is_warmup) t GROUP BY exercise_id`,[userId]);
}
export async function getWorkout(id,userId,client={query}) {
  const row=(await client.query('SELECT * FROM workouts WHERE id=$1 AND user_id=$2',[id,userId])).rows[0];
  if(!row) fail(404,'Тренировка не найдена');
  row.performed_at=typeof row.performed_at === 'string' ? row.performed_at : new Date(row.performed_at).toLocaleDateString('en-CA');
  row.exercises=(await client.query(`SELECT we.*,e.title,e.slug,COALESCE((SELECT json_agg(s ORDER BY s.set_number) FROM sets s WHERE s.workout_exercise_id=we.id),'[]') sets FROM workout_exercises we JOIN exercises e ON e.id=we.exercise_id WHERE we.workout_id=$1 ORDER BY we.position`,[id])).rows;
  return row;
}
export async function listWorkouts(userId,from,to) {
  return (await query(`SELECT w.*,count(DISTINCT we.id)::int exercise_count,COALESCE(sum(s.weight_kg*s.reps) FILTER(WHERE NOT s.is_warmup),0) volume,
   COALESCE((SELECT json_agg(e.title ORDER BY x.position) FROM workout_exercises x JOIN exercises e ON e.id=x.exercise_id WHERE x.workout_id=w.id),'[]') exercise_titles
   FROM workouts w LEFT JOIN workout_exercises we ON we.workout_id=w.id LEFT JOIN sets s ON s.workout_exercise_id=we.id
   WHERE w.user_id=$1 AND ($2::date IS NULL OR w.performed_at >= $2) AND ($3::date IS NULL OR w.performed_at <= $3)
   GROUP BY w.id ORDER BY w.performed_at DESC,w.id DESC`,[userId,from||null,to||null])).rows;
}
export async function writeWorkout(userId,b,id) {
  return transaction(async client=>{
    await client.query('SELECT id FROM users WHERE id=$1 FOR UPDATE',[userId]);
    let row;
    if(id) row=(await client.query('UPDATE workouts SET title=$1,performed_at=$2,duration_min=$3,notes=$4 WHERE id=$5 AND user_id=$6 RETURNING *',[b.title.trim(),b.performed_at,b.duration_min || null,b.notes||null,id,userId])).rows[0];
    else row=(await client.query('INSERT INTO workouts(user_id,title,performed_at,duration_min,notes) VALUES($1,$2,$3,$4,$5) RETURNING *',[userId,b.title.trim(),b.performed_at,b.duration_min||null,b.notes||null])).rows[0];
    if(!row) fail(404,'Тренировка не найдена');
    await client.query('DELETE FROM workout_exercises WHERE workout_id=$1',[row.id]);
    for (const [i,ex] of b.exercises.entries()) {
      const allowed=await client.query('SELECT id FROM exercises WHERE id=$1 AND (is_published OR EXISTS(SELECT 1 FROM users WHERE id=$2 AND role=$3))',[ex.exercise_id,userId,'admin']);
      if(!allowed.rowCount) fail(422,'Упражнение недоступно',{exercises:'Обновите список упражнений'});
      const we=(await client.query('INSERT INTO workout_exercises(workout_id,exercise_id,position,notes) VALUES($1,$2,$3,$4) RETURNING id',[row.id,ex.exercise_id,i,ex.notes||null])).rows[0];
      for(const [j,s] of ex.sets.entries()) await client.query('INSERT INTO sets(workout_exercise_id,set_number,weight_kg,reps,rpe,is_warmup) VALUES($1,$2,$3,$4,$5,$6)',[we.id,j+1,s.weight_kg,s.reps,s.rpe||null,!!s.is_warmup]);
    }
    await records(client,userId); return getWorkout(row.id,userId,client);
  });
}
export async function deleteWorkout(id,userId) {
  return transaction(async client=>{
    await client.query('SELECT id FROM users WHERE id=$1 FOR UPDATE',[userId]);
    const result=await client.query('DELETE FROM workouts WHERE id=$1 AND user_id=$2',[id,userId]);
    if(!result.rowCount) fail(404,'Тренировка не найдена');
    await records(client,userId);
  });
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\utils\errors.js

```js
export class HttpError extends Error {
  constructor(status, message, fields, code) { super(message); this.status = status; this.fields = fields; this.code = code || `HTTP_${status}`; }
}
export const fail = (status, message, fields) => { throw new HttpError(status, message, fields); };
export const wrap = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\db\seed.js

```js
import 'dotenv/config';
import bcrypt from 'bcryptjs';
import { pool,transaction } from './pool.js';
import { records } from '../services/workouts.js';
export const seedExercises = [
 ['barbell-squat','Приседания со штангой','legs','barbell','intermediate','Базовое движение для силы ног и ягодиц. Развивает устойчивость корпуса и контроль движения.','Установите гриф на верх трапеций, стопы на ширине плеч.\nНа вдохе отведите таз назад и опуститесь до комфортной глубины.\nСохраняя спину нейтральной, поднимитесь с выдохом.','glutes'],
 ['bench-press','Жим штанги лёжа','chest','barbell','intermediate','Базовый жим для грудных мышц с участием трицепса. Используйте страховку или ограничители.','Лягте на скамью, сведите лопатки и поставьте стопы на пол.\nСнимите гриф и опустите к нижней части груди без отбива.\nВыжмите вверх, удерживая запястья над локтями.','triceps'],
 ['deadlift','Становая тяга','back','barbell','advanced','Силовое упражнение для задней цепи. Работайте с весом, позволяющим сохранять нейтральную спину.','Встаньте серединой стопы под гриф, возьмитесь за него снаружи ног.\nНапрягите корпус, оттолкнитесь ногами и поднимите штангу близко к телу.\nРазогните таз без отклонения назад и плавно верните гриф.','glutes'],
 ['pull-ups','Подтягивания','back','pullup','intermediate','Вертикальная тяга с собственным весом для широчайших мышц и бицепса.','Возьмитесь за перекладину чуть шире плеч.\nОпустите плечи и подтяните грудь к перекладине без раскачки.\nМедленно опуститесь до контролируемого виса.','biceps'],
 ['push-ups','Отжимания от пола','chest','bodyweight','beginner','Доступное упражнение на грудь, трицепс и стабильность корпуса. При необходимости начните с высокой опоры.','Поставьте ладони немного шире плеч, вытяните тело в линию.\nСогните локти под углом около 45 градусов и приблизьте грудь к полу.\nОттолкнитесь, не прогибая поясницу.','triceps'],
 ['plank','Планка','abs','bodyweight','beginner','Статическое упражнение для устойчивости корпуса. В дневнике отмечайте секунды в поле повторов.','Поставьте локти под плечами, вытяните ноги.\nНапрягите пресс и ягодицы, не допускайте прогиба.\nДышите ровно и завершите подход до потери положения.','glutes'],
 ['dumbbell-press','Жим гантелей сидя','shoulders','dumbbell','intermediate','Вертикальный жим для дельтовидных мышц с независимым движением рук.','Сядьте с опорой спины, удерживайте гантели у плеч.\nВыжмите гантели вверх без чрезмерного прогиба.\nМедленно опустите локти до комфортного уровня.','triceps'],
 ['lunges','Выпады с гантелями','legs','dumbbell','beginner','Одностороннее движение для ног и ягодиц, развивающее баланс.','Встаньте прямо, гантели держите по бокам.\nСделайте шаг назад и согните обе ноги, удерживая переднюю стопу на полу.\nОттолкнитесь передней ногой и вернитесь в стойку.','glutes'],
 ['biceps-curl','Сгибания на бицепс','biceps','dumbbell','beginner','Изолированная работа на бицепс без раскачивания корпуса.','Встаньте прямо, ладони направьте вперёд.\nСогните руки, сохраняя локти рядом с корпусом.\nОпустите гантели медленнее, чем поднимали.'],
 ['triceps-extension','Разгибания рук на блоке','triceps','machine','beginner','Изолированное разгибание локтя для трицепса на верхнем блоке.','Возьмите рукоять и прижмите локти к бокам.\nРазогните руки, не наклоняя корпус вслед за рукоятью.\nКонтролируемо вернитесь в исходное положение.'],
 ['leg-press','Жим ногами','legs','machine','beginner','Тренажёрное движение для мышц бёдер с фиксированной траекторией.','Поставьте стопы в середину платформы на ширине плеч.\nОпустите платформу до глубины, при которой таз не отрывается.\nВыжмите без резкого замыкания коленей.','glutes'],
 ['romanian-deadlift','Румынская тяга','glutes','barbell','intermediate','Движение с акцентом на ягодицы и заднюю поверхность бедра.','Держите гриф у бёдер, слегка согните колени.\nОтведите таз назад и скользите грифом вдоль ног.\nПри ощущении натяжения бедра верните таз вперёд.','legs'],
 ['lateral-raise','Махи гантелями в стороны','shoulders','dumbbell','beginner','Изолированное упражнение для средней части дельтовидных мышц.','Держите лёгкие гантели по бокам, слегка согнув локти.\nРазведите руки до уровня плеч без рывка.\nМедленно опустите, сохраняя плечи расслабленными.'],
 ['bent-over-row','Тяга штанги в наклоне','back','barbell','intermediate','Горизонтальная тяга для мышц спины и контроля лопаток.','Наклонитесь с прямой спиной, слегка согнув колени.\nПотяните гриф к поясу, ведя локти назад.\nОпустите руки без округления поясницы.','biceps'],
 ['dips','Отжимания на брусьях','triceps','bars','advanced','Жим с собственным весом для трицепса и грудных мышц. Избегайте болезненной глубины.','Займите упор на брусьях и опустите плечи.\nСогните локти, слегка наклонив корпус.\nВыжмите себя вверх без раскачивания.','chest'],
 ['crunch','Скручивания','abs','bodyweight','beginner','Небольшое сгибание корпуса для прямой мышцы живота.','Лягте на спину и согните ноги, руки у висков.\nНа выдохе приподнимите лопатки без тяги за голову.\nМедленно опуститесь, сохраняя напряжение пресса.'],
 ['kettlebell-swing','Махи гирей','glutes','kettlebell','intermediate','Динамическое разгибание таза для задней цепи и общей работоспособности.','Поставьте гирю впереди и возьмитесь за ручку двумя руками.\nЗаведите гирю между ног за счёт сгибания таза.\nРазогните таз, направляя гирю до уровня груди без подъёма руками.','legs'],
 ['band-row','Тяга резинки к поясу','back','band','beginner','Горизонтальная тяга с эластичным сопротивлением для домашней тренировки.','Надёжно закрепите резинку на уровне пояса.\nПотяните рукояти к корпусу, сводя лопатки.\nМедленно выпрямите руки, не теряя натяжения.','biceps'],
 ['glute-bridge','Ягодичный мост','glutes','bodyweight','beginner','Разгибание таза лёжа с акцентом на ягодичные мышцы.','Лягте на спину и поставьте стопы ближе к тазу.\nПоднимите таз, сохраняя рёбра опущенными.\nСожмите ягодицы и плавно вернитесь вниз.','legs'],
 ['goblet-squat','Гоблет-присед','legs','kettlebell','beginner','Приседание с гирей у груди, удобное для освоения техники.','Возьмите гирю за дужки и держите у груди.\nОпуститесь между коленями, сохраняя пятки на полу.\nПоднимитесь, направляя колени по линии стоп.','glutes'],
 ['hammer-curl','Молотковые сгибания','biceps','dumbbell','beginner','Сгибание рук нейтральным хватом для плечевой мышцы и бицепса.','Держите гантели ладонями к корпусу.\nСогните руки, не перемещая локти вперёд.\nПлавно опустите гантели.'],
 ['lat-pulldown','Тяга верхнего блока','back','machine','beginner','Вертикальная тяга в тренажёре, подходящая для подготовки к подтягиваниям.','Зафиксируйте бёдра под валиками и возьмитесь за рукоять.\nПотяните рукоять к верхней части груди, опуская локти.\nПлавно верните руки вверх без рывка.','biceps'],
 ['face-pull','Тяга каната к лицу','shoulders','machine','intermediate','Работа задних дельт и мышц, стабилизирующих лопатки.','Установите блок на уровне лица и возьмите канат.\nПотяните концы каната к вискам, разводя локти.\nВерните руки вперёд без подъёма плеч.','back'],
 ['calf-raise','Подъёмы на носки','legs','bodyweight','beginner','Движение для икроножных мышц с полной контролируемой амплитудой.','Встаньте у устойчивой опоры, стопы параллельны.\nПоднимитесь на носки и задержитесь на секунду.\nМедленно опустите пятки без пружинящего движения.'],
 ['hanging-leg-raise','Подъём ног в висе','abs','pullup','advanced','Упражнение на пресс в висе с контролем положения таза.','Повисните на перекладине, стабилизируя плечи.\nНа выдохе поднимите колени и слегка подкрутите таз.\nОпустите ноги, не допуская раскачки.'],
 ['band-walk','Шаги с резинкой','glutes','band','beginner','Боковые шаги для мышц, стабилизирующих таз и колени.','Расположите резинку выше коленей и слегка присядьте.\nСделайте шаг в сторону, сохраняя натяжение.\nПодтяните вторую ногу без заваливания коленей внутрь.'],
 ['incline-press','Жим гантелей на наклонной','chest','dumbbell','intermediate','Жим с умеренным наклоном скамьи для верхней части грудных мышц.','Установите спинку под углом около 30 градусов.\nОпустите гантели по бокам груди с контролем локтей.\nВыжмите вверх, сохраняя лопатки сведёнными.','triceps'],
 ['bulgarian-squat','Болгарские приседания','legs','dumbbell','advanced','Односторонний присед для квадрицепсов и ягодиц с задней ногой на опоре.','Поставьте подъём задней стопы на невысокую скамью.\nОпуститесь вниз, сгибая переднюю ногу и сохраняя баланс.\nОттолкнитесь передней стопой и поднимитесь.','glutes']
];
try {
 await transaction(async c=>{
  const muscles=[['chest','Грудь'],['back','Спина'],['shoulders','Плечи'],['biceps','Бицепс'],['triceps','Трицепс'],['legs','Ноги'],['abs','Пресс'],['glutes','Ягодицы']];
  const equipment=[['barbell','Штанга'],['dumbbell','Гантели'],['pullup','Турник'],['bars','Брусья'],['machine','Тренажёр'],['kettlebell','Гири'],['band','Резинки'],['bodyweight','Вес тела']];
  for(const [slug,name] of muscles) await c.query('INSERT INTO muscle_groups(slug,name) VALUES($1,$2) ON CONFLICT DO NOTHING',[slug,name]);
  for(const [slug,name] of equipment) await c.query('INSERT INTO equipment(slug,name) VALUES($1,$2) ON CONFLICT DO NOTHING',[slug,name]);
  for(const [email,username,password,role] of [['admin@happyfit.local','Саша','admin12345','admin'],['demo@happyfit.local','Алексей','demo12345','user']]) await c.query('INSERT INTO users(email,username,password_hash,role) VALUES($1,$2,$3,$4) ON CONFLICT DO NOTHING',[email,username,await bcrypt.hash(password,12),role]);
  const admin=(await c.query('SELECT id FROM users WHERE email=$1',['admin@happyfit.local'])).rows[0];
  const photos=['photo-1571019613454-1cb2f99b2d8b','photo-1534438327276-14e5300c3a48','photo-1517836357463-d25dfeac3438','photo-1518611012118-696072aa579a'];
  for(const [i,[slug,title,muscle,eq,difficulty,description,technique,secondary]] of seedExercises.entries()) {
   const e=(await c.query("INSERT INTO exercises(slug,title,description,technique,vk_video_url,thumbnail_url,difficulty,duration_sec,created_by) VALUES($1,$2,$3,$4,$5,$6,$7,$8,$9) ON CONFLICT(slug) DO NOTHING RETURNING id",[slug,title,description,technique,'https://vk.com/video_ext.php?oid=-1&id=0000&hd=2',`https://images.unsplash.com/${photos[i%photos.length]}?auto=format&fit=crop&w=900&q=80`,difficulty,60+i%4*30,admin.id])).rows[0];
   if(!e) continue;
   await c.query('INSERT INTO exercise_muscles SELECT $1,id,TRUE FROM muscle_groups WHERE slug=$2',[e.id,muscle]);
   if(secondary) await c.query('INSERT INTO exercise_muscles SELECT $1,id,FALSE FROM muscle_groups WHERE slug=$2',[e.id,secondary]);
   await c.query('INSERT INTO exercise_equipment SELECT $1,id FROM equipment WHERE slug=$2',[e.id,eq]);
  }
  const demo=(await c.query('SELECT id FROM users WHERE email=$1',['demo@happyfit.local'])).rows[0];
  const count=Number((await c.query('SELECT count(*) FROM workouts WHERE user_id=$1',[demo.id])).rows[0].count);
  if(!count) {
   const demoSlugs=['barbell-squat','bench-press','deadlift','dumbbell-press','lunges','biceps-curl'];
   const available=(await c.query('SELECT id,slug FROM exercises WHERE slug=ANY($1::text[])',[demoSlugs])).rows;
   const ex=demoSlugs.map(slug=>available.find(e=>e.slug===slug));
   for(let i=0;i<12;i++) {
    const w=(await c.query("INSERT INTO workouts(user_id,title,performed_at,duration_min,notes) VALUES($1,$2,CURRENT_DATE-$3::int,$4,$5) RETURNING id",[demo.id,['Сильнее с каждым днём','Ноги + корпус','Верх тела'][i%3],55-i*5,40+i%4*5,'Хороший темп. Следим за техникой.'])).rows[0];
    for(let j=0;j<3;j++) {
     const we=(await c.query('INSERT INTO workout_exercises(workout_id,exercise_id,position) VALUES($1,$2,$3) RETURNING id',[w.id,ex[(i%2*3+j)%ex.length].id,j])).rows[0];
     const base=i%2===0?[40,30,50]:[10,12,8];
     for(let k=0;k<3;k++) await c.query('INSERT INTO sets(workout_exercise_id,set_number,weight_kg,reps,rpe,is_warmup) VALUES($1,$2,$3,$4,$5,FALSE)',[we.id,k+1,base[j]+i*(i%2===0?2.5:.5),10-k,7+k]);
    }
   }
   await records(c,demo.id);
  }
 });console.log('Seed готов: 28 упражнений, 8 + 8 справочников, администратор и демо-пользователь с 12 тренировками. Существующие данные сохранены.');
}catch(error){console.error(error);process.exitCode=1;}
finally{await pool.end();}

```

## 📄 C:\Users\Саня\Desktop\упглеб\server\db\seed.sql

```sql
-- Справочники и упражнения наполняются параметризованными запросами в seed.js.
-- Пароли генерируются bcryptjs (cost 12), не хранятся в SQL.

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\css\base.css

```css
@import url('https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;12..96,800&family=Instrument+Serif:ital@0;1&family=Manrope:wght@400;500;600;700;800&display=swap');
@import url('./tokens.css');
@import url('./layout.css');
@import url('./components.css');
@import url('./pages/app.css');
@layer reset{*,*::before,*::after{box-sizing:border-box}body,h1,h2,h3,p,figure{margin:0}button,input,textarea,select{font:inherit}button,a,input,select,textarea{-webkit-tap-highlight-color:transparent}img,svg{max-width:100%;display:block}button{cursor:pointer}a{color:inherit;text-decoration:none}button{color:inherit}input,select,textarea{min-width:0}button:disabled{cursor:wait;opacity:.55}[hidden]{display:none!important}}
@layer base{
 html{scroll-behavior:smooth;scroll-padding-top:110px}body{font-family:var(--sans);font-size:14px;color:var(--ink);background:var(--bg);line-height:1.6;overflow-x:clip}body::before{content:'';position:fixed;inset:0;pointer-events:none;z-index:99;opacity:.035;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Cpath fill='%23000' filter='url(%23n)' opacity='.5' d='M0 0h180v180H0z'/%3E%3C/svg%3E")}
 h1,h2,h3{font-family:var(--display);font-weight:800;letter-spacing:-.055em;line-height:1.02}h1{font-size:clamp(44px,7.5vw,100px)}h2{font-size:clamp(32px,4.5vw,56px)}h3{font-size:24px;letter-spacing:-.035em}p{max-width:65ch}::selection{background:var(--lime);color:var(--ink)}:focus-visible{outline:3px solid var(--ink);outline-offset:4px;box-shadow:0 0 0 7px var(--lime)}small{font-size:12px}em{font-family:var(--serif);font-weight:400}mark{background:var(--lime);padding:0 6px}hr{border:0;border-top:var(--border);margin:24px 0}.muted{color:#655f53}.eyebrow{font-size:11px;font-weight:800;letter-spacing:.15em;text-transform:uppercase;display:flex;align-items:center;gap:10px}.eyebrow::before{content:'';width:8px;height:8px;border-radius:50%;background:var(--ink)}.accent{color:var(--violet)}.skip{position:fixed;top:-70px;left:15px;z-index:1000;background:var(--lime);padding:15px}.skip:focus{top:10px}
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\css\components.css

```css
@layer components{
 .btn{display:inline-flex;justify-content:center;align-items:center;gap:12px;border:var(--border);padding:13px 20px;background:transparent;font-size:12px;font-weight:800;line-height:1.4;transition:transform .2s var(--spring),box-shadow .2s var(--spring);white-space:nowrap}.btn svg{width:18px;height:18px;flex-shrink:0}.btn.primary{background:var(--ink);color:var(--lime);box-shadow:3px 3px 0 #14141430}.btn.sticker{background:var(--lime);box-shadow:var(--shadow)}.btn.pink{background:var(--pink);box-shadow:var(--shadow)}.btn.small{padding:8px 12px;font-size:11px}.btn:hover{transform:translate(-2px,-2px);box-shadow:6px 6px 0 var(--ink)}.btn.primary:hover{box-shadow:5px 5px 0 var(--violet)}.icon-btn{border:var(--border);background:var(--card);width:36px;height:36px;display:inline-grid;place-items:center;flex-shrink:0}.icon-btn svg{width:17px;height:17px}.text-link{display:inline-flex;align-items:center;gap:12px;font-weight:800;border-bottom:1px solid;padding-bottom:4px;font-size:12px}.text-link svg{width:18px;height:18px}.chip{display:inline-flex;align-items:center;gap:5px;border:1px solid var(--ink);border-radius:25px;font-size:10px;font-weight:700;padding:4px 10px;background:var(--bg)}.badge{display:inline-block;padding:5px 11px;border:1px solid var(--ink);font-size:9px;font-weight:800;letter-spacing:.08em;text-transform:uppercase;background:var(--lime);transform:rotate(-3deg)}.badge.intermediate{background:var(--sky)}.badge.advanced{background:var(--pink)}.card{border:var(--border);background:var(--card);padding:26px}.exercise-card{padding:0;transition:transform .25s var(--spring),box-shadow .25s;border:var(--border);background:var(--card);position:relative;min-width:0;container-type:inline-size}.exercise-card:hover{transform:translateY(-5px) rotate(-.6deg);box-shadow:5px 6px 0 var(--ink)}.exercise-cover{position:relative;display:block;aspect-ratio:1.55;overflow:hidden;background:var(--sky);border-bottom:var(--border)}.exercise-cover img{width:100%;height:100%;object-fit:cover;filter:saturate(.65);transition:transform .5s}.exercise-card:hover img{transform:scale(1.04)}.exercise-cover .badge{position:absolute;top:15px;left:15px}.play{display:grid;place-items:center;width:42px;height:42px;border:var(--border);background:var(--card);border-radius:50%}.play svg{width:17px;height:17px}.exercise-cover>.play{position:absolute;bottom:14px;right:14px}.exercise-body{padding:20px}.exercise-body h3{font-size:21px;line-height:1.15;margin-bottom:15px}.exercise-body .row{gap:6px}.exercise-meta{display:flex;justify-content:space-between;align-items:center;margin-top:18px;padding-top:12px;border-top:1px solid #d8d1c5;font-size:10px;color:#655f53}.exercise-meta svg{width:15px;height:15px}.field{display:grid;gap:6px;min-width:0}.field>span:first-child,.field>label{font-size:11px;font-weight:800}.field input,.field select,.field textarea,.input{width:100%;border:1.5px solid var(--ink);background:var(--card);padding:12px;font-size:13px;border-radius:0}.field textarea{resize:vertical;min-height:95px}.field input:focus,.field select:focus,.field textarea:focus{outline:2px solid var(--violet);outline-offset:1px}.field-error{color:#ac2248;font-size:11px;min-height:0}.field:has([aria-invalid=true]) input,.field [aria-invalid=true]{border-color:#ac2248}.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}.full{grid-column:1/-1}.check-chip{cursor:pointer;display:inline-flex;align-items:center;gap:5px;font-size:11px}.check-chip input{accent-color:var(--ink)}.check-chip>span{padding:7px 11px;border:1px solid var(--ink);border-radius:24px;transition:background .15s}.check-chip input{position:absolute;opacity:0;width:1px;height:1px}.check-chip:has(input:checked)>span{background:var(--lime)}.check-chip:has(input:checked)>span::before{content:'✓ ';font-weight:800}.check-chip:has(input:focus-visible)>span{outline:3px solid var(--violet);outline-offset:2px}.form-error{color:#a51f43;font-size:12px}.pagination{display:flex;align-items:center;justify-content:center;gap:15px;margin-top:30px}.empty{padding:55px 20px;text-align:center;border:2px dashed #aaa18f;display:grid;justify-items:center;gap:15px;grid-column:1/-1}.empty>svg{width:90px;height:90px;transform:rotate(-8deg)}.empty h3{font-size:27px}.empty p{color:#655f53}.skeleton{height:320px;background:linear-gradient(100deg,#e3ddcf 30%,#f9f6ed 45%,#e3ddcf 60%);background-size:250% 100%;animation:shimmer 1.4s infinite;border:var(--border);transform:rotate(-.4deg)}.skeleton.short{height:180px}.toasts{position:fixed;bottom:24px;right:24px;z-index:200;display:grid;gap:12px;max-width:min(400px,calc(100% - 40px))}.toast{border:var(--border);box-shadow:var(--shadow);padding:16px 18px;background:var(--lime);display:flex;align-items:center;gap:20px;font-size:12px;font-weight:700;animation:toast-in .25s var(--spring)}.toast.error{background:var(--pink)}.toast.info{background:var(--sky)}.toast button{border:0;background:none;font-size:20px}.modal{border:var(--border);padding:0;background:var(--bg);color:var(--ink);width:min(850px,calc(100% - 28px));max-height:90dvh;box-shadow:8px 8px 0 var(--ink)}.modal::backdrop{background:#141414a6;backdrop-filter:blur(5px)}.modal-head{display:flex;justify-content:space-between;align-items:center;gap:15px;padding:22px 26px;border-bottom:var(--border);position:sticky;top:0;background:var(--lime);z-index:2}.modal-head h2{font-size:27px}.modal-body{padding:26px}.body-locked{overflow:hidden}.stat{padding:24px;border:var(--border);position:relative;overflow:hidden}.stat small{font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:.08em}.stat strong{display:block;font-family:var(--display);font-size:48px;letter-spacing:-.06em;line-height:1.2;margin-top:12px}.stats-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:18px}.stats-grid>.stat:nth-child(4n+1){background:var(--lime)}.stats-grid>.stat:nth-child(4n+2){background:var(--violet);color:white}.stats-grid>.stat:nth-child(4n+3){background:var(--sky)}.stats-grid>.stat:nth-child(4n+4){background:var(--pink)}.table-wrap{overflow:auto;border:var(--border);background:var(--card)}table{width:100%;border-collapse:collapse;font-size:12px;text-align:left}th,td{padding:15px;border-bottom:1px solid #cfc8bc}th{background:var(--lime);white-space:nowrap;font-size:10px;text-transform:uppercase}th button{border:0;background:none;font-weight:800;text-align:left}td .row{gap:6px}.chart{width:100%;height:auto;overflow:visible}.chart text{font:11px var(--sans);fill:#655f53}.chart .bar{fill:var(--lime);stroke:var(--ink);stroke-width:1.5}.chart .bar:hover{fill:var(--violet)}.chart .grid-line{stroke:#d8d1c5;stroke-dasharray:3 4}.chart .line{fill:none;stroke:var(--violet);stroke-width:3}.chart .dot{fill:var(--lime);stroke:var(--ink);stroke-width:2}.heatmap{display:grid;grid-template-rows:repeat(7,13px);grid-auto-flow:column;grid-auto-columns:minmax(8px,1fr);gap:5px;margin-top:22px}.heat-cell{border:1px solid #c8c1b5;background:#eee8dc}.heat-cell.active{background:var(--lime);border-color:var(--ink)}.reading-progress{position:fixed;top:0;left:0;height:4px;background:var(--violet);z-index:100;transform-origin:left;animation:reading linear;animation-timeline:scroll()}.cursor{position:fixed;left:0;top:0;width:10px;height:10px;border-radius:50%;background:var(--violet);pointer-events:none;z-index:300;opacity:0;transition:width .15s,height .15s;mix-blend-mode:multiply}.cursor.active{width:28px;height:28px;background:var(--pink)}
 @container(max-width:240px){.exercise-body h3{font-size:18px}}
 @keyframes shimmer{to{background-position:-250% 0}}@keyframes toast-in{from{transform:translateY(20px);opacity:0}}@keyframes reading{from{transform:scaleX(0)}to{transform:scaleX(1)}}
 @media(max-width:767px){.card{padding:20px}.stats-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.stat{padding:17px}.stat strong{font-size:35px}.stat small{font-size:9px}.form-grid{grid-template-columns:1fr}.toasts{bottom:85px;right:18px}.modal-body{padding:18px}.modal-head{padding:18px}.table-wrap table,.table-wrap tbody,.table-wrap tr,.table-wrap td{display:block}.table-wrap thead{display:none}.table-wrap tr{padding:12px;border-bottom:var(--border)}.table-wrap td{border:0;padding:5px 0;overflow-wrap:anywhere}.table-wrap td::before{content:attr(data-label) ' ';font-size:10px;font-weight:800;color:#655f53;margin-right:10px}.heatmap{gap:3px;grid-template-rows:repeat(7,10px)}}
 @supports not(animation-timeline:scroll()){.reading-progress{display:none}}
 @media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.001ms!important;animation-iteration-count:1!important;transition-duration:.001ms!important;scroll-behavior:auto!important}.cursor{display:none!important}.btn:hover,.exercise-card:hover{transform:none}.reveal{opacity:1!important;transform:none!important}}
}
@layer components{.cursor-trail{width:20px;height:20px;background:var(--violet);transition:transform .13s ease-out}.chart-interactive{position:relative}.chart-tooltip{position:absolute;max-width:180px;padding:7px 11px;background:var(--ink);color:var(--lime);font-size:11px;box-shadow:3px 3px 0 var(--violet);pointer-events:none;z-index:3}.chart .bar{animation:grow-bar .6s ease-out;transform-box:fill-box;transform-origin:bottom}@keyframes grow-bar{from{transform:scaleY(0)}to{transform:scaleY(1)}}}
@layer components{.mobile-page{display:none}.logo img{transition:transform .2s var(--spring)}.logo:hover img{transform:rotate(8deg)}@media(max-width:767px){.mobile-page{display:inline-flex}.desktop-page{display:none}}}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\css\layout.css

```css
@layer layout{
 .wrap{width:min(1320px,calc(100% - 88px));margin-inline:auto}.site-header{height:94px;border-bottom:var(--border);position:relative;z-index:20;background:var(--bg)}.header-inner{height:100%;display:flex;align-items:center;justify-content:space-between;gap:30px}.logo{display:flex;align-items:center;gap:9px;font-family:var(--display);font-weight:800;font-size:29px;letter-spacing:-1.5px;white-space:nowrap}.logo svg{width:43px;height:43px;transition:transform .2s var(--spring)}.logo:hover svg{transform:rotate(8deg)}.desktop-nav{display:flex;gap:30px;align-items:center;font-size:12px;font-weight:700}.desktop-nav a{position:relative;padding:8px 0}.desktop-nav a[aria-current=page]::after{content:'';height:5px;background:var(--lime);position:absolute;bottom:4px;left:-4px;right:-4px;z-index:-1}.header-actions{display:flex;align-items:center;gap:18px;font-size:12px;font-weight:700}.avatar-small{width:34px;height:34px;border:var(--border);border-radius:50%;object-fit:cover}.site-footer{border-top:var(--border);padding:40px 0 28px}.footer-top,.footer-bottom{display:flex;align-items:center;justify-content:space-between;gap:20px}.footer-bottom{margin-top:35px;padding-top:20px;border-top:1px solid #cfc8bc;font-size:11px;color:#655f53}.footer-links{display:flex;gap:24px;font-size:12px}.bottom-nav{display:none}.page{padding-block:55px 85px;min-height:70vh}.page-heading{display:flex;align-items:end;justify-content:space-between;gap:24px;margin-bottom:36px}.page-heading h1{font-size:clamp(42px,6.5vw,82px)}.page-heading .eyebrow{margin-bottom:18px}.two-col{display:grid;grid-template-columns:1.3fr 1fr;gap:32px}.section{padding-block:75px}.section-top{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:30px}.grid-3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:24px}.grid-2{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:24px}.stack{display:grid;gap:20px}.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.spread{display:flex;align-items:center;justify-content:space-between;gap:16px}.content-narrow{max-width:760px;margin-inline:auto}.admin-layout{display:grid;grid-template-columns:210px minmax(0,1fr);gap:35px}.admin-sidebar{background:var(--ink);color:var(--card);padding:24px;align-self:start;position:sticky;top:24px;display:grid;gap:10px}.admin-sidebar a{padding:12px;border-bottom:1px solid #555;font-weight:700}.admin-sidebar a[aria-current=page]{color:var(--lime)}
 @media(max-width:1023px){.wrap{width:calc(100% - 48px)}.desktop-nav{gap:18px}.header-actions{gap:12px}.grid-3{grid-template-columns:repeat(2,minmax(0,1fr))}.two-col{grid-template-columns:1fr}.admin-layout{grid-template-columns:160px minmax(0,1fr);gap:20px}}
 @media(max-width:767px){.wrap{width:calc(100% - 36px)}.site-header{height:76px}.logo{font-size:25px}.logo svg{width:35px;height:35px}.desktop-nav,.header-actions>.login-link{display:none}.header-actions .btn{font-size:11px;padding:10px 12px}.header-inner{gap:10px}.bottom-nav{display:flex;position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:var(--border);z-index:40;justify-content:space-around;padding:9px 5px max(9px,env(safe-area-inset-bottom));box-shadow:0 -4px 0 #14141408}.bottom-nav a{display:grid;justify-items:center;font-size:9px;gap:4px}.bottom-nav svg{width:21px;height:21px}.bottom-nav a[aria-current=page]{background:var(--lime);border-radius:5px}.site-footer{padding-bottom:95px}.footer-top,.footer-bottom{align-items:start;flex-direction:column}.footer-links{flex-wrap:wrap;gap:15px}.page{padding-block:32px 55px}.page-heading{align-items:start;flex-direction:column;gap:18px;margin-bottom:26px}.section{padding-block:45px}.grid-3,.grid-2{grid-template-columns:1fr}.section-top{align-items:start}.section-top .btn{font-size:11px;padding:10px}.admin-layout{grid-template-columns:1fr}.admin-sidebar{position:static;display:flex;overflow:auto;padding:10px;gap:8px}.admin-sidebar a{white-space:nowrap;font-size:11px;padding:8px}.admin-sidebar .eyebrow{display:none}}
}
@layer layout{.header-actions>.row svg{width:20px;height:20px}@media(max-width:767px){.header-actions>a.row{display:none}}}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\css\pages\app.css

```css
@layer pages{
 .hero{display:grid;grid-template-columns:1.15fr 1fr;gap:30px;padding-top:48px;padding-bottom:43px;position:relative}.hero-copy{position:relative;z-index:2}.hero-copy .eyebrow{font-size:10px;margin-bottom:24px}.hero h1{font-size:clamp(50px,6.95vw,104px);line-height:.99;letter-spacing:-.07em;position:relative}.hero h1 em{font-size:1.19em;letter-spacing:-.055em;color:var(--violet);line-height:.83;display:inline-block;padding-right:20px}.hero h1 .smile-inline{position:absolute;right:12%;top:0;display:inline-block;width:.63em;height:.63em;vertical-align:middle;margin-left:.04em;transform:rotate(12deg)}.hero-description{font-size:13px;max-width:350px;line-height:1.8;margin-top:26px}.hero-buttons{display:flex;gap:14px;margin-top:24px;flex-wrap:wrap}.hero-community{display:flex;gap:13px;align-items:center;margin-top:28px;font-size:10px;line-height:1.6}.community-faces{display:flex;padding-left:6px}.community-faces span{width:28px;height:28px;border-radius:50%;border:1.5px solid var(--ink);background:var(--sky);display:grid;place-items:center;font-size:14px;margin-left:-6px}.community-faces span:nth-child(2){background:var(--pink)}.community-faces span:nth-child(3){background:var(--lime)}.hero-art{position:relative;min-height:490px;margin-top:8px}.polaroid{position:absolute;border:var(--border);background:var(--card);padding:10px 10px 15px;box-shadow:5px 6px 0 var(--ink);width:68%;transform:rotate(7deg);top:20px;right:12px}.polaroid img{width:100%;height:290px;object-fit:cover;filter:saturate(.55)}.polaroid figcaption{display:flex;justify-content:space-between;align-items:center;margin-top:12px;font-size:10px;font-weight:800;letter-spacing:.05em}.polaroid.second{width:51%;top:224px;left:6px;right:auto;transform:rotate(-8deg);z-index:3}.polaroid.second img{height:165px;object-position:center 35%}.hero-star{position:absolute;left:4%;top:3px;width:135px;height:135px;z-index:5;background:var(--lime);clip-path:polygon(50% 0,60% 18%,79% 7%,81% 29%,100% 31%,88% 50%,100% 69%,79% 72%,79% 94%,60% 82%,50% 100%,40% 81%,21% 94%,20% 72%,0 69%,12% 50%,0 31%,21% 28%,21% 7%,40% 18%);display:grid;place-content:center;text-align:center;font-size:12px;font-weight:800;line-height:1.3;transform:rotate(-13deg)}.hero-star strong{font-size:29px;letter-spacing:-2px}.hero-note{position:absolute;right:3%;bottom:11px;font-family:var(--serif);font-style:italic;font-size:22px;line-height:1.05;transform:rotate(6deg);z-index:5}.hero-note svg{width:60px;height:45px;margin-left:24px;transform:rotate(-15deg)}.tape{position:absolute;top:-12px;left:30%;width:95px;height:28px;background:#c6ff3da6;transform:rotate(-7deg);z-index:4;border-left:2px dashed #9abc3e;border-right:2px dashed #9abc3e}.tiny-sticker{position:absolute;background:var(--violet);color:white;font-size:11px;font-weight:800;line-height:1.3;padding:13px 16px;bottom:144px;right:-5px;z-index:6;transform:rotate(7deg);border:var(--border);box-shadow:3px 3px 0 var(--ink)}.hero-doodle{position:absolute;right:6px;top:-18px;width:56px;height:56px;transform:rotate(10deg)}.marquee{background:var(--lime);border-block:var(--border);overflow:hidden;transform:rotate(-1.2deg);margin-block:10px 0;padding:13px 0}.marquee-track{display:flex;width:max-content;animation:marquee 35s linear infinite}.marquee span{font-family:var(--display);font-size:22px;font-weight:800;letter-spacing:-.04em;white-space:nowrap;padding-right:30px}.marquee:hover .marquee-track{animation-play-state:paused}.why{padding-top:65px}.why .section-top h2{font-size:46px}.section-kicker{font-family:var(--serif);font-style:italic;font-size:24px;transform:rotate(-4deg);color:var(--violet)}.bento{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px}.bento-card{min-height:200px;border:var(--border);padding:25px;position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:start;justify-content:space-between}.bento-card:first-child{grid-column:span 2;background:var(--violet);color:white}.bento-card:nth-child(2){background:var(--lime)}.bento-card:nth-child(3){background:var(--pink)}.bento-card:nth-child(4){background:var(--sky)}.bento-card:nth-child(5){background:var(--orange)}.bento-card:nth-child(6){grid-column:span 2;background:var(--card)}.bento-card h3{font-size:27px;max-width:230px;z-index:1}.bento-card p{font-size:11px;margin-top:10px;max-width:245px}.bento-card svg{width:35px;height:35px;margin-bottom:20px}.bento-card:first-child svg{position:absolute;right:24px;bottom:20px;width:115px;height:115px;transform:rotate(-15deg);color:var(--lime)}.bento-card:last-child::after{content:'∞';position:absolute;right:30px;bottom:0;font-family:var(--serif);font-size:140px;color:var(--violet);line-height:1}.preview-scroll{display:flex;gap:22px;overflow:auto;padding:5px 6px 18px;scroll-snap-type:x mandatory;scrollbar-width:thin;scrollbar-color:var(--ink) transparent}.preview-scroll>.exercise-card{flex:0 0 calc((100% - 44px)/3);scroll-snap-align:start}.steps{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:42px;margin-top:45px}.step{border-top:var(--border);padding-top:20px}.step-number{font-family:var(--display);font-size:76px;line-height:1;letter-spacing:-.08em;color:var(--violet);display:block;margin-bottom:15px}.step h3{font-size:23px}.step p{font-size:12px;color:#655f53;margin-top:12px}.cta{background:var(--lime);padding:45px;display:flex;align-items:center;justify-content:space-between;gap:25px;border:var(--border);margin-bottom:65px;clip-path:polygon(15px 0,100% 0,100% calc(100% - 15px),calc(100% - 15px) 100%,0 100%,0 15px)}.cta h2{font-size:50px}.cta p{margin-top:10px;font-size:12px}.catalog-layout{display:grid;grid-template-columns:235px minmax(0,1fr);gap:30px}.filters{position:sticky;top:24px;align-self:start;border:var(--border);padding:22px;background:var(--card)}.filter-group{border:0;border-top:1px solid #d8d1c5;padding:18px 0 0;margin:18px 0 0;min-width:0}.filter-group legend{float:none;font-size:11px;font-weight:800;margin-bottom:12px;width:auto;padding-right:8px}.filter-group .row{gap:7px}.filter-group .check-chip>span{font-size:10px;padding:5px 9px}.catalog-results>.spread{margin-bottom:20px}.catalog-results .grid-3{gap:18px}.catalog-results .exercise-body{padding:17px}.catalog-results .exercise-body h3{font-size:19px}.sort-select{background:transparent;border:1px solid var(--ink);padding:8px;font-size:11px}.filter-toggle,.filter-close{display:none}.search-box{position:relative}.search-box input{padding-right:35px}.search-clear{position:absolute;right:8px;top:10px;border:0;background:none}.exercise-detail{display:grid;grid-template-columns:minmax(0,1.65fr) minmax(280px,1fr);gap:35px}.exercise-detail h1{font-size:clamp(40px,5vw,70px);margin-block:20px}.video-box{aspect-ratio:16/9;border:var(--border);position:relative;background:var(--ink);overflow:hidden;margin-block:25px}.video-box img{width:100%;height:100%;object-fit:cover;opacity:.5}.video-box iframe{width:100%;height:100%;border:0}.video-overlay{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;color:white;text-align:center;padding:20px}.video-overlay .play{width:62px;height:62px;background:var(--lime);color:var(--ink)}.video-overlay p{font-size:11px}.technique{padding:0;list-style:none;counter-reset:technique;display:grid;gap:20px;margin-top:25px}.technique li{counter-increment:technique;display:flex;align-items:start;gap:18px;font-size:13px}.technique li::before{content:'0' counter(technique);font-family:var(--display);font-size:28px;color:var(--violet);line-height:1.1}.exercise-sidebar{position:sticky;top:24px;align-self:start;display:grid;gap:22px;background:var(--lime);border:var(--border);padding:28px;box-shadow:var(--shadow)}.exercise-sidebar .btn{width:100%}.exercise-sidebar h3{margin-bottom:10px}.workout-card{display:grid;grid-template-columns:70px minmax(0,1fr) auto;gap:20px;align-items:start;border:var(--border);background:var(--card);padding:25px;box-shadow:3px 3px 0 #14141420}.workout-date{border:var(--border);text-align:center;background:var(--lime);padding:8px 4px;transform:rotate(-3deg);font-size:10px}.workout-date strong{display:block;font-size:29px;font-family:var(--display);line-height:1.1}.workout-card h3{font-size:23px}.workout-card .row{margin-top:12px}.workout-stats{display:flex;gap:16px;font-size:11px;margin-top:8px;color:#655f53}.month-control{display:flex;align-items:center;gap:12px;font-size:13px;font-weight:800}.workout-editor{display:grid;gap:20px}.editor-exercise{border:var(--border);padding:16px;background:var(--card)}.editor-exercise h3{font-size:19px}.set-grid{display:grid;grid-template-columns:25px 1fr 1fr 65px 55px 30px;gap:8px;align-items:center;margin-top:8px}.set-grid input{width:100%;padding:8px;border:1px solid var(--ink);background:var(--bg);font-size:12px}.set-grid input[type=checkbox]{width:18px;height:18px;accent-color:var(--ink)}.set-grid.labels{font-size:9px;font-weight:800;margin-top:18px}.set-grid .icon-btn{width:28px;height:30px}.editor-total{padding:14px;background:var(--lime);font-size:12px;font-weight:800;border:var(--border)}.auth-page{min-height:75vh;display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:40px;position:relative;padding-block:60px}.auth-art h1{font-size:clamp(64px,8vw,120px);transform:rotate(-5deg);color:var(--violet);line-height:.9}.auth-art p{margin-top:30px;max-width:320px}.auth-art svg{width:120px;height:120px;margin-top:30px;transform:rotate(-12deg)}.auth-card{max-width:450px;width:100%;border:var(--border);box-shadow:7px 7px 0 var(--ink);padding:35px;background:var(--card);justify-self:end}.auth-card h2{font-size:33px;margin-bottom:12px}.auth-card>p{font-size:12px;color:#655f53;margin-bottom:25px}.auth-card form{display:grid;gap:18px}.auth-switch{font-size:12px;margin-top:23px}.auth-switch a{text-decoration:underline;font-weight:800}.password-meter{display:flex;gap:5px;margin-top:7px}.password-meter span{height:4px;flex:1;background:#d9d2c6}.password-meter span.on{background:var(--violet)}.profile-avatar{width:96px;height:96px;border:var(--border);border-radius:50%;background:var(--pink);display:grid;place-items:center;font-size:40px;object-fit:cover}.record-card{position:relative;overflow:hidden;background:var(--card);border:var(--border);padding:25px}.record-card::after{content:'';position:absolute;inset:0;background:linear-gradient(100deg,transparent,white,transparent);transform:translateX(-150%);opacity:.5;transition:transform .7s}.record-card:hover::after{transform:translateX(150%)}.record-card h3{font-size:21px;margin:12px 0}.record-card strong{font-size:30px}.record-card .eyebrow{color:var(--violet)}.error-page{min-height:70vh;display:grid;justify-items:center;align-content:center;text-align:center;gap:22px;padding-block:60px}.error-number{font-family:var(--display);font-size:clamp(130px,24vw,280px);font-weight:800;letter-spacing:-.1em;line-height:.9;transform:rotate(-7deg);color:var(--violet);text-shadow:5px 5px 0 var(--ink)}.error-page h1{font-size:clamp(27px,4vw,44px);max-width:650px}.error-page>svg{width:90px;height:60px}.reveal{opacity:0;transform:translateY(18px);transition:opacity .6s,transform .6s}.reveal.visible{opacity:1;transform:none}.chart-box{padding:26px;border:var(--border);background:var(--card);margin-top:26px}.chart-box h3{margin-bottom:24px}.readonly-sets{display:grid;gap:7px;margin-top:15px;font-size:12px}.readonly-sets p{padding:10px;background:var(--bg)}.calendar-pop{border:var(--border);padding:8px;background:var(--card)}.drawer-backdrop{display:none}.avatar-crop{max-height:300px;max-width:100%;margin:auto;border-radius:50%;object-fit:cover;aspect-ratio:1}.dictionary-row{padding-block:14px;border-bottom:1px solid #ccc;display:flex;align-items:center;justify-content:space-between;gap:10px}.dictionary-row small{display:block;color:#655f53}
 @keyframes marquee{to{transform:translateX(-50%)}}
 @media(min-width:1440px){.hero{padding-top:60px}.hero-art{min-height:520px}.polaroid img{height:320px}.polaroid.second{top:250px}}
 @media(max-width:1023px){.hero{gap:10px}.hero h1{font-size:7.5vw}.hero-art{min-height:460px}.polaroid{width:80%}.polaroid img{height:270px}.polaroid.second{width:65%;top:235px;left:-20px}.polaroid.second img{height:140px}.hero-star{left:-20px;top:-5px;width:105px;height:105px;font-size:10px}.hero-star strong{font-size:25px}.hero-note{bottom:0;font-size:19px}.tiny-sticker{right:-10px;bottom:125px;font-size:10px;padding:9px}.bento{grid-template-columns:repeat(2,minmax(0,1fr))}.catalog-layout{grid-template-columns:210px minmax(0,1fr);gap:20px}.catalog-results .grid-3{grid-template-columns:repeat(2,minmax(0,1fr))}.exercise-detail{grid-template-columns:minmax(0,1.5fr) minmax(230px,1fr);gap:22px}.exercise-sidebar{padding:20px}.workout-card{grid-template-columns:60px minmax(0,1fr)}.workout-card>.row{grid-column:2}.auth-art h1{font-size:8vw}}
 @media(max-width:767px){.hero{grid-template-columns:1fr;padding-top:30px;gap:20px;padding-bottom:25px}.hero h1{font-size:clamp(38px,11.4vw,82px)}.hero-copy .eyebrow{font-size:9px;margin-bottom:20px}.hero-description{margin-top:20px;font-size:12px}.hero-buttons{gap:10px;margin-top:20px}.hero-buttons .btn{font-size:10px;padding:12px 13px}.hero-community{margin-top:23px}.hero-art{min-height:390px;max-width:440px;width:100%;margin:12px auto 0}.polaroid{width:65%;right:15px;top:15px}.polaroid img{height:235px}.polaroid.second{width:51%;top:185px;left:8px}.polaroid.second img{height:130px}.hero-star{left:0;top:0;width:105px;height:105px}.tiny-sticker{right:0;bottom:100px}.hero-note{bottom:0;right:5%;font-size:20px}.hero-doodle{top:-10px;right:5px;width:40px}.marquee{padding:10px 0}.marquee span{font-size:17px}.why{padding-top:40px}.why .section-top h2{font-size:32px}.section-kicker{font-size:19px}.bento{gap:12px}.bento-card{padding:18px;min-height:175px}.bento-card h3{font-size:23px}.bento-card p{font-size:10px}.bento-card:first-child,.bento-card:last-child{grid-column:span 2}.bento-card:first-child{min-height:190px}.bento-card:first-child svg{width:80px;height:80px;right:18px;bottom:18px}.preview-scroll>.exercise-card{flex-basis:82%}.steps{grid-template-columns:1fr;gap:25px;margin-top:25px}.step{position:relative;padding-left:80px;min-height:100px}.step-number{position:absolute;left:0;top:20px;font-size:60px}.step p{font-size:12px}.cta{padding:30px 23px;flex-direction:column;align-items:start;margin-bottom:40px}.cta h2{font-size:39px}.catalog-layout{grid-template-columns:1fr}.filter-toggle{display:inline-flex}.filters{display:none;position:fixed;inset:auto 0 0;max-height:85dvh;overflow:auto;z-index:80;padding:24px;border:var(--border);background:var(--bg)}.filters.open{display:block}.filter-close{display:inline-grid;float:right}.drawer-backdrop.open{display:block;position:fixed;inset:0;background:#14141488;z-index:79}.catalog-results .grid-3{grid-template-columns:1fr}.catalog-results .exercise-body h3{font-size:23px}.exercise-detail{grid-template-columns:1fr}.exercise-sidebar{position:static}.workout-card{padding:17px;gap:15px}.workout-card h3{font-size:21px}.workout-card>.row{grid-column:1/-1}.workout-stats{gap:10px;flex-wrap:wrap}.set-grid{grid-template-columns:18px 1fr 1fr 42px 30px 26px;gap:4px}.set-grid input{padding:7px 4px;font-size:11px}.set-grid.labels{font-size:8px}.editor-exercise{padding:12px}.auth-page{grid-template-columns:1fr;padding-block:35px;gap:30px}.auth-art h1{font-size:55px}.auth-art p,.auth-art svg{display:none}.auth-card{justify-self:center;padding:25px;max-width:100%}.chart-box{padding:18px}.record-card{padding:20px}}
}
@layer pages{.editor-exercise>.spread{align-items:start}.editor-exercise>.spread>.row{flex-wrap:nowrap;gap:4px}.editor-exercise>.spread>.row .btn{padding:6px 8px}}
@layer pages{.record-card>svg{width:35px;height:35px;margin-top:14px}.page-heading h1{overflow-wrap:anywhere}}
@layer pages{.video-fallback{font-size:11px;color:#655f53;margin-block:-10px 28px}.exercise-detail article>h2{font-size:30px;margin-top:30px}.exercise-detail article>.stack{margin-top:30px}}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\css\tokens.css

```css
@layer reset,base,layout,components,pages,utilities;
@layer base {
 :root{--bg:#F5EFE6;--ink:#141414;--lime:#C6FF3D;--violet:#7B5EFF;--pink:#FF5C8A;--sky:#8ED5FF;--orange:#FF8A3D;--muted:#8A8578;--card:#FFFDF7;--border:2px solid var(--ink);--shadow:4px 4px 0 var(--ink);--spring:cubic-bezier(.2,.9,.3,1.2);--sans:'Manrope',Arial,sans-serif;--display:'Bricolage Grotesque','Manrope',sans-serif;--serif:'Instrument Serif',Georgia,serif;}
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\403.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Недостаточно прав"><meta name="theme-color" content="#C6FF3D"><title>403 — только для своих — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/error.js"></script></head><body data-page="403"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\404.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Страница не найдена"><meta name="theme-color" content="#C6FF3D"><title>404 — потерялись? — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/error.js"></script></head><body data-page="404"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\500.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Ошибка сервера"><meta name="theme-color" content="#C6FF3D"><title>500 — небольшой перерыв — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/error.js"></script></head><body data-page="500"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\admin\dictionaries.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Мышцы и оборудование HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Справочники · Админ — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/admin.js"></script></head><body data-page="admin/dictionaries"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\admin\exercises.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Управление каталогом HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Упражнения · Админ — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/admin.js"></script></head><body data-page="admin/exercises"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\admin\index.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Панель администратора HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Пульт управления — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/admin.js"></script></head><body data-page="admin/index"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\admin\users.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Управление пользователями HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Пользователи · Админ — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/admin.js"></script></head><body data-page="admin/users"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\diary.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Ваши тренировки, подходы и новые достижения"><meta name="theme-color" content="#C6FF3D"><title>Дневник тренировок — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/diary.js"></script></head><body data-page="diary"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\exercise.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Видео, техника выполнения и история подходов"><meta name="theme-color" content="#C6FF3D"><title>Техника упражнения — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/exercise.js"></script></head><body data-page="exercise"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\exercises.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Каталог упражнений с видео и фильтрами"><meta name="theme-color" content="#C6FF3D"><title>Упражнения — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/exercises.js"></script></head><body data-page="exercises"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\index.html

```html
<!doctype html>
<html lang="ru">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="theme-color" content="#C6FF3D"><meta name="description" content="HappyFit — упражнения с видео, дневник тренировок и ваш прогресс. Двигайтесь в удовольствие."><title>HappyFit — потей с улыбкой</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/home.js"></script></head>
<body><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" tabindex="-1">
<section class="hero wrap" aria-labelledby="hero-title"><div class="hero-copy"><div class="eyebrow">Твоё тело. Твой темп. Твои правила.</div><h1 id="hero-title">ПОТЕЙ<br>С <em>улыбкой</em><br>КАЖДЫЙ ДЕНЬ<span id="hero-smile"></span></h1><p class="hero-description">Меньше «надо», больше «хочу». Находи упражнения, собирай тренировки и замечай, как становишься сильнее. В своём ритме.</p><div class="hero-buttons"><a class="btn primary" href="/exercises.html">Смотреть упражнения <span aria-hidden="true">↗</span></a><a class="btn ghost" href="/diary.html">Начать дневник <span aria-hidden="true">＋</span></a></div><div class="hero-community"><div class="community-faces" aria-hidden="true"><span>☺</span><span>☺</span><span>☺</span><span>↗</span></div><p><strong>Сильнее вместе.</strong><br>Для новичков, любителей и тебя.</p></div></div>
<div class="hero-art"><figure class="polaroid"><span class="tape" aria-hidden="true"></span><img src="https://images.unsplash.com/photo-1518611012118-696072aa579a?auto=format&amp;fit=crop&amp;w=900&amp;q=85" alt="Спортсменка тренируется в светлом зале" width="600" height="500" fetchpriority="high"><figcaption><span>ДВИЖЕНИЕ — ЭТО ЖИЗНЬ</span><span>↗ HF / 01</span></figcaption></figure><figure class="polaroid second"><img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&amp;fit=crop&amp;w=600&amp;q=85" alt="Силовая тренировка в спортивном зале" width="400" height="300"><figcaption><span>ТВОЙ ЛИЧНЫЙ РЕКОРД ↗</span><span>☺</span></figcaption></figure><div class="hero-star"><strong>100%</strong>твоего<br>настроения</div><div class="tiny-sticker">НЕ ИДЕАЛЬНО.<br>ЗАТО В КАЙФ.</div><div class="hero-note">просто начни.<br>остальное придёт<span id="hero-arrow"></span></div><span id="hero-doodle"></span></div></section>
<div class="marquee" aria-label="Тяни. Приседай. Жми. Беги. Не сдавайся. Дыши."><div class="marquee-track" aria-hidden="true"><span>ТЯНИ ✳ ПРИСЕДАЙ ✳ ЖМИ ✳ БЕГИ ✳ НЕ СДАВАЙСЯ ✳ ДЫШИ ✳</span><span>ТЯНИ ✳ ПРИСЕДАЙ ✳ ЖМИ ✳ БЕГИ ✳ НЕ СДАВАЙСЯ ✳ ДЫШИ ✳</span><span>ТЯНИ ✳ ПРИСЕДАЙ ✳ ЖМИ ✳ БЕГИ ✳ НЕ СДАВАЙСЯ ✳ ДЫШИ ✳</span><span>ТЯНИ ✳ ПРИСЕДАЙ ✳ ЖМИ ✳ БЕГИ ✳ НЕ СДАВАЙСЯ ✳ ДЫШИ ✳</span></div></div>
<section class="section why wrap"><div class="section-top"><div><div class="eyebrow">Без лишнего. Всё по делу.</div><h2>ТВОЙ ФИТНЕС.<br>ТВОЁ <em>счастливое место.</em></h2></div><span class="section-kicker">здесь всё для тебя ↙</span></div><div class="bento" id="benefits"></div></section>
<section class="section wrap"><div class="section-top"><div><div class="eyebrow">Найди своё движение</div><h2>НАЧНЁМ С БАЗЫ</h2></div><a class="text-link" href="/exercises.html">Весь каталог ↗</a></div><div id="preview" class="preview-scroll" aria-label="Популярные упражнения"></div></section>
<section class="section wrap"><div class="eyebrow">Большие перемены с маленького шага</div><h2>ПРОСТО. КАК <em>раз, два, три.</em></h2><div class="steps"><article class="step reveal"><span class="step-number">01</span><h3>Найди своё упражнение</h3><p>Выбирай по мышцам, оборудованию и уровню. Посмотри технику — и вперёд.</p></article><article class="step reveal"><span class="step-number">02</span><h3>Собери тренировку</h3><p>Запиши подходы, вес и повторы. Всё важное — в твоём дневнике.</p></article><article class="step reveal"><span class="step-number">03</span><h3>Замечай свой прогресс</h3><p>Личные рекорды и графики покажут: твои усилия не проходят зря.</p></article></div></section>
<section class="wrap cta"><div><h2>НУ ЧТО, <em>погнали?</em></h2><p>Твоя лучшая тренировка ещё впереди. Начни её здесь.</p></div><a class="btn primary" href="/register.html">Зарегистрироваться ↗</a></section></main><noscript>Для работы HappyFit включите JavaScript.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\login.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Войдите в HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Вход — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/login.js"></script></head><body data-page="login"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\profile.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Настройки профиля HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Мой профиль — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/profile.js"></script></head><body data-page="profile"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\progress.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Объём тренировок, динамика и личные рекорды"><meta name="theme-color" content="#C6FF3D"><title>Мой прогресс — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/progress.js"></script></head><body data-page="progress"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\register.html

```html
<!doctype html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="Присоединяйтесь к HappyFit"><meta name="theme-color" content="#C6FF3D"><title>Регистрация — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/login.js"></script></head><body data-page="register"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\assets\favicon.svg

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="14" fill="#C6FF3D"/><g fill="none" stroke="#141414" stroke-width="4" stroke-linecap="round"><path d="M12 23v18m7-23v28m26-28v28m7-23v18M19 32h26M25 39q7 9 14 0"/><path d="M26 26h1m10 0h1"/></g></svg>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\assets\workout.svg

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 390"><path fill="#8ed5ff" d="M0 0h600v390H0z"/><circle cx="300" cy="195" r="125" fill="#c6ff3d" stroke="#141414" stroke-width="5"/><g fill="none" stroke="#141414" stroke-width="12" stroke-linecap="round"><path d="M190 165v60m25-85v110m170-110v110m25-85v60m-195-30h170m-110 35q25 30 50 0m-60-60h2m66 0h2"/></g></svg>

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\animations.js

```js
export function initAnimations(){const observer=new IntersectionObserver(entries=>entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add('visible');observer.unobserve(entry.target);}}),{threshold:.12});document.querySelectorAll('.reveal').forEach(n=>observer.observe(n));if(matchMedia('(prefers-reduced-motion:reduce)').matches)return;const art=document.querySelector('.hero-art');if(art) addEventListener('scroll',()=>{art.style.translate=`0 ${Math.min(scrollY*.06,35)}px`;},{passive:true});}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\api.js

```js
let refreshing;
function csrfToken(){return document.cookie.split('; ').find(x=>x.startsWith('csrf_token='))?.split('=')[1]||'';}
export async function api(path,options={},retry=true) {
 const headers={...options.headers};
 if(options.body && !(options.body instanceof FormData)) headers['Content-Type']='application/json';
 if(options.method && options.method!=='GET') headers['X-CSRF-Token']=csrfToken();
 let response;
 try{response=await fetch('/api'+path,{...options,headers,credentials:'same-origin',body:options.body && !(options.body instanceof FormData)?JSON.stringify(options.body):options.body});}
 catch{throw new Error('Нет связи с сервером. Проверьте подключение.');}
 if(response.status===401 && retry && !['/auth/login','/auth/register','/auth/refresh','/auth/logout'].includes(path)) {
  if(!refreshing) refreshing=api('/auth/refresh',{method:'POST'},false).finally(()=>refreshing=null);
  try{await refreshing;}catch{const error=new Error('Войдите в аккаунт');error.status=401;throw error;}
  return api(path,options,false);
 }
 const data=await response.json().catch(()=>({error:{message:'Не удалось прочитать ответ сервера'}}));
 if(!response.ok){const error=new Error(data.error?.message||'Ошибка запроса');error.status=response.status;error.fields=data.error?.fields;throw error;}
 return data;
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\app.js

```js
import { h,icon,link } from './ui.js';
import { currentUser,user } from './auth.js';
import { initAnimations } from './animations.js';
import { initCursor } from './cursor.js';
const routes=[['Главная','/','home'],['Упражнения','/exercises.html','grid'],['Дневник','/diary.html','diary'],['Прогресс','/progress.html','chart'],['Профиль','/profile.html','user']];
const active=href=>location.pathname===href || href==='/' && location.pathname==='/index.html';
export function logo(){return h('a',{class:'logo',href:'/','aria-label':'HappyFit — главная'},h('img',{src:'/assets/favicon.svg',alt:'',width:42,height:42}),'happyfit',h('span',{class:'logo-dot'},'.'));}
export async function init() {
 await currentUser();
 const header=document.querySelector('#site-header');
 if(header) header.replaceChildren(h('div',{class:'wrap header-inner'},logo(),h('nav',{class:'desktop-nav','aria-label':'Главная навигация'},routes.slice(1,4).map(([name,href])=>h('a',{href,'aria-current':active(href)?'page':null},name))),h('div',{class:'header-actions'},user?h('a',{href:'/profile.html',class:'row'},user.avatar_url?h('img',{src:user.avatar_url,alt:'',class:'avatar-small'}):icon('user'),user.username):h('a',{href:'/login.html',class:'login-link'},'Войти'),user?.role==='admin'?link('ADMIN','/admin/','small sticker',null):link(user?'Мой дневник':'Присоединиться',user?'/diary.html':'/register.html','sticker', 'arrow'))));
 const footer=document.querySelector('#site-footer');
 if(footer) footer.replaceChildren(h('div',{class:'wrap'},h('div',{class:'footer-top'},logo(),h('div',{class:'footer-links'},h('a',{href:'/exercises.html'},'Упражнения'),h('a',{href:'/diary.html'},'Дневник'),h('a',{href:'/progress.html'},'Прогресс'),h('a',{href:'/profile.html'},'Личный кабинет'))),h('div',{class:'footer-bottom'},h('span',{},'© '+new Date().getFullYear()+' HappyFit. Движение в удовольствие.'),h('span',{},'Слушайте своё тело. Техника важнее веса.'),h('span',{},'Сделано с улыбкой ↗'))));
 document.body.append(h('nav',{class:'bottom-nav','aria-label':'Мобильная навигация'},routes.map(([name,href,glyph])=>h('a',{href,'aria-current':active(href)?'page':null},icon(glyph),name))));
 initAnimations();initCursor();return user;
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\auth.js

```js
import { api } from './api.js';
export let user=null;
export async function currentUser(){try{user=await api('/auth/me');}catch(error){if(error.status!==401) console.warn(error.message);user=null;}return user;}
export async function requireUser(admin=false){if(!user) await currentUser();if(!user){location.href='/login.html?next='+encodeURIComponent(location.pathname+location.search);return null;}if(admin && user.role!=='admin'){location.href='/403.html';return null;}return user;}
export function safeNext(value){try{const u=new URL(value||'/diary.html',location.origin);return u.origin===location.origin && !u.pathname.startsWith('//')?u.pathname+u.search:'/diary.html';}catch{return '/diary.html';}}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\charts.js

```js
import { svg,h,money,empty } from './ui.js';
function interactive(chart){
 const tooltip=h('div',{class:'chart-tooltip',role:'tooltip',hidden:true});const host=h('div',{class:'chart-interactive'},chart,tooltip);
 chart.querySelectorAll('.bar,.dot').forEach(mark=>{
  function show(event){tooltip.textContent=mark.querySelector('title')?.textContent||'';tooltip.hidden=false;const bounds=host.getBoundingClientRect(),rect=mark.getBoundingClientRect();const x=event.type==='pointermove'?event.clientX-bounds.left:rect.left-bounds.left;tooltip.style.left=Math.max(5,Math.min(x,bounds.width-175))+'px';tooltip.style.top=Math.max(0,rect.top-bounds.top-40)+'px';}
  mark.addEventListener('pointermove',show);mark.addEventListener('focus',show);mark.addEventListener('pointerleave',()=>tooltip.hidden=true);mark.addEventListener('blur',()=>tooltip.hidden=true);
 });return host;
}
export function barChart(data,labelKey='week',valueKey='volume') {
 const w=780,height=250,left=58,bottom=35,top=15,plotH=height-bottom-top;
 const max=Math.max(1,...data.map(d=>Number(d[valueKey])))*1.1;
 const chart=svg('svg',{viewBox:`0 0 ${w} ${height}`,class:'chart',role:'img','aria-label':'Столбиковый график'});
 for(let i=0;i<5;i++){const y=top+plotH*i/4;chart.append(svg('line',{x1:left,y1:y,x2:w-10,y2:y,class:'grid-line'}));const t=svg('text',{x:left-9,y:y+4,'text-anchor':'end'});t.textContent=money(max*(1-i/4));chart.append(t);}
 const step=(w-left-12)/Math.max(data.length,1);
 data.forEach((d,i)=>{const value=Number(d[valueKey]);const bar=svg('rect',{x:left+i*step+step*.18,y:top+plotH-value/max*plotH,width:step*.64,height:Math.max(1,value/max*plotH),class:'bar',tabindex:0});const title=svg('title');title.textContent=String(d[labelKey]).slice(0,10)+': '+money(value);bar.append(title);chart.append(bar);if(data.length<=12 || i%5===0){const t=svg('text',{x:left+i*step+step/2,y:height-10,'text-anchor':'middle'});t.textContent=new Date(d[labelKey]).toLocaleDateString('ru-RU',{day:'numeric',month:'short'});chart.append(t);}});
 return interactive(chart);
}
export function lineChart(data) {
 if(!data.length)return empty('Первый подход — начало истории','Добавьте это упражнение в тренировку, и здесь появится динамика.');
 const chart=svg('svg',{viewBox:'0 0 780 230',class:'chart',role:'img','aria-label':'Динамика рабочего веса'}),max=Math.max(1,...data.map(x=>Number(x.weight)))*1.15;
 const point=(d,i)=>[55+i*650/Math.max(1,data.length-1),185-Number(d.weight)/max*150];
 chart.append(svg('path',{d:data.map((d,i)=>(i?'L':'M')+point(d,i).join(' ')).join(' '),class:'line'}));
 data.forEach((d,i)=>{const [x,y]=point(d,i),dot=svg('circle',{cx:x,cy:y,r:5,class:'dot',tabindex:0}),title=svg('title');title.textContent=d.performed_at+': '+money(d.weight)+' кг';dot.append(title);chart.append(dot);const label=svg('text',{x,y:y-13,'text-anchor':'middle'});label.textContent=money(d.weight);chart.append(label);if(data.length<9 || i%3===0){const t=svg('text',{x,y:215,'text-anchor':'middle'});t.textContent=new Date(d.performed_at).toLocaleDateString('ru-RU',{day:'numeric',month:'short'});chart.append(t);}});return interactive(chart);
}
export function heatmap(dates){const host=h('div',{class:'heatmap',role:'img','aria-label':'Дни тренировок за 90 дней'});const now=new Date();for(let i=89;i>=0;i--){const d=new Date(now);d.setDate(d.getDate()-i);const key=d.toLocaleDateString('en-CA',{timeZone:'Asia/Yekaterinburg'});host.append(h('div',{class:'heat-cell'+(dates.includes(key)?' active':''),title:key+(dates.includes(key)?' · тренировка':' · отдых')}));}return host;}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\cursor.js

```js
export function initCursor(){if(!matchMedia('(pointer:fine)').matches || matchMedia('(prefers-reduced-motion:reduce)').matches)return;const dot=document.createElement('div'),trail=document.createElement('div');dot.className='cursor';trail.className='cursor cursor-trail';document.body.append(dot,trail);document.addEventListener('pointermove',event=>{for(const node of [dot,trail]){node.style.opacity=node===dot?'.7':'.25';node.style.transform=`translate(${event.clientX-5}px,${event.clientY-5}px)`;}dot.classList.toggle('active',!!event.target.closest('a,button'));});document.addEventListener('pointerleave',()=>{dot.style.opacity='0';trail.style.opacity='0';});}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\admin.js

```js
import { init } from '../app.js';
import { requireUser } from '../auth.js';
import { api } from '../api.js';
import { $,h,heading,button,field,selectField,modal,confirmAction,toast,renderTable,levels,date,money,skeleton,showError,icon } from '../ui.js';
import { formError,bindValidation } from '../validators.js';
import { barChart } from '../charts.js';
await init();const user=await requireUser(true);
const translitMap={а:'a',б:'b',в:'v',г:'g',д:'d',е:'e',ё:'e',ж:'zh',з:'z',и:'i',й:'y',к:'k',л:'l',м:'m',н:'n',о:'o',п:'p',р:'r',с:'s',т:'t',у:'u',ф:'f',х:'kh',ц:'ts',ч:'ch',ш:'sh',щ:'sch',ъ:'',ы:'y',ь:'',э:'e',ю:'yu',я:'ya'};
const slugify=value=>value.toLowerCase().split('').map(c=>translitMap[c]??c).join('').replace(/[^a-z0-9]+/g,'-').replace(/^-|-$/g,'').slice(0,120);
if(user){
 const page=document.body.dataset.page,content=h('div');
 const nav=h('aside',{class:'admin-sidebar'},h('div',{class:'eyebrow'},'Пульт управления'),[['Обзор','index'],['Упражнения','exercises'],['Пользователи','users'],['Справочники','dictionaries']].map(([label,key])=>h('a',{href:'/admin/'+key+'.html','aria-current':page==='admin/'+key?'page':null},label)),h('a',{href:'/'},'← На сайт'));
 $('#main').replaceChildren(heading('Привет, '+user.username,'АДМИН-ПАНЕЛЬ'),h('div',{class:'admin-layout'},nav,content));
 async function dashboard(){skeleton(content,2);try{const data=await api('/admin/stats');content.removeAttribute('aria-busy');content.replaceChildren(h('div',{class:'stats-grid'},[['Пользователи',data.users],['Упражнения',data.exercises],['Тренировки',data.workouts],['Среднее время, мин',data.average_duration||0]].map(([label,n])=>h('div',{class:'stat'},h('small',{},label),h('strong',{},n)))),h('section',{class:'chart-box'},h('h3',{},'Новые лица · 30 дней'),barChart(data.registrations,'day','count')),h('section',{class:'section'},h('h2',{},'В ТОПЕ ДВИЖЕНИЯ'),renderTable([['title','Упражнение'],['count','Добавлений']],data.top)),h('section',{},h('h2',{},'ПОСЛЕДНИЕ ТРЕНИРОВКИ'),renderTable([['username','Участник'],['title','Тренировка'],['performed_at','Дата',date]],data.recent)));}catch(error){showError(content,error,dashboard);}}
 async function exerciseForm(existing=null){
  try{const [muscles,equipment]=await Promise.all([api('/meta/muscles'),api('/meta/equipment')]);const b=existing||{};
   const form=h('form',{class:'stack'},h('div',{class:'form-grid'},field('Название','title',{value:b.title||'',required:true,minlength:3,maxlength:150}),field('Slug','slug',{value:b.slug||'',required:true,pattern:'[a-z0-9-]{3,120}'}),selectField('Уровень','difficulty',Object.entries(levels),b.difficulty||'beginner'),field('Длительность видео, сек','duration_sec',{type:'number',min:1,max:3600,value:b.duration_sec||60}),field('Описание','description',{type:'textarea',value:b.description||'',required:true,minlength:10,maxlength:10000}),field('Техника: каждый шаг с новой строки','technique',{type:'textarea',value:b.technique||'',required:true,minlength:10,maxlength:10000}),field('VK embed URL','vk_video_url',{type:'url',value:b.vk_video_url||'',required:true,placeholder:'https://vk.com/video_ext.php?oid=…&id=…'}),field('Превью (Unsplash или /assets/)','thumbnail_url',{value:b.thumbnail_url||''})),h('fieldset',{class:'filter-group'},h('legend',{},'Мышцы · отметьте основные отдельно'),h('div',{class:'stack'},muscles.map(m=>h('div',{class:'row'},h('label',{class:'check-chip'},h('input',{type:'checkbox',name:'muscles',value:m.id,checked:b.muscles?.some(x=>x.id===m.id)}),h('span',{},m.name)),h('label',{class:'check-chip'},h('input',{type:'checkbox',name:'primary',value:m.id,checked:b.muscles?.some(x=>x.id===m.id&&x.is_primary)}),h('span',{},'Основная')))))),h('fieldset',{class:'filter-group'},h('legend',{},'Оборудование'),h('div',{class:'row'},equipment.map(eq=>h('label',{class:'check-chip'},h('input',{type:'checkbox',name:'equipment',value:eq.id,checked:b.equipment?.some(x=>x.id===eq.id)}),h('span',{},eq.name))))),h('label',{class:'check-chip'},h('input',{type:'checkbox',name:'is_published',checked:b.is_published??true}),h('span',{},'Опубликовано')),h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn primary'},b.id?'Сохранить изменения':'Создать упражнение'));
   if(!b.id)form.elements.title.addEventListener('input',()=>form.elements.slug.value=slugify(form.elements.title.value));
   bindValidation(form);const dialog=modal(b.id?'Редактируем упражнение':'Новое движение',form);
   form.addEventListener('submit',async e=>{e.preventDefault();const data=new FormData(form),payload=Object.fromEntries(data),primary=data.getAll('primary');payload.muscles=data.getAll('muscles').map(id=>({id:Number(id),is_primary:primary.includes(id)}));payload.equipment=data.getAll('equipment').map(Number);payload.is_published=data.has('is_published');const submit=form.querySelector('[type=submit]');submit.disabled=true;try{await api('/admin/exercises'+(b.id?'/'+b.id:''),{method:b.id?'PUT':'POST',body:payload});dialog.close();toast('Упражнение сохранено');loadExercises();}catch(error){formError(form,error);}finally{submit.disabled=false;}});
  }catch(error){toast(error.message,'error');}
 }
 let exercisePage=1,exerciseQuery='',exerciseDifficulty='',exerciseMuscle='',exerciseRequest=0;
 const exerciseTable=h('div'),exercisePagination=h('div',{class:'pagination'});
 async function loadExercises(){const id=++exerciseRequest;skeleton(exerciseTable,1);try{const data=await api('/admin/exercises?page='+exercisePage+'&q='+encodeURIComponent(exerciseQuery)+'&difficulty='+exerciseDifficulty+'&muscles='+exerciseMuscle);if(id!==exerciseRequest)return;exerciseTable.removeAttribute('aria-busy');exerciseTable.replaceChildren(renderTable([['title','Название'],['difficulty','Уровень',v=>levels[v]],['is_published','Статус',v=>v?'Опубликовано':'Черновик'],['popularity','В тренировках']],data.items,row=>h('div',{class:'row'},button('Изменить',async()=>{try{exerciseForm(await api('/admin/exercises/'+row.id));}catch(error){toast(error.message,'error');}},'small'),button(row.is_published?'Скрыть':'Публиковать',async()=>{try{const b=await api('/admin/exercises/'+row.id);b.equipment=b.equipment.map(x=>x.id);b.is_published=!b.is_published;await api('/admin/exercises/'+row.id,{method:'PUT',body:b});loadExercises();}catch(error){toast(error.message,'error');}},'small'),button('Удалить',async()=>{if(await confirmAction('Удалить «'+row.title+'»? Упражнения с историей удалить нельзя; их можно скрыть.'))try{await api('/admin/exercises/'+row.id,{method:'DELETE'});toast('Упражнение удалено');loadExercises();}catch(error){toast(error.message,'error');}},'small'))));paginate(exercisePagination,data.pagination,p=>{exercisePage=p;loadExercises();});}catch(error){showError(exerciseTable,error,loadExercises);}}
 function paginate(host,p,action){host.replaceChildren();if(p.page>1)host.append(button('←',()=>action(p.page-1),'small'));host.append(h('span',{},`${p.page} / ${p.pages||1} · ${p.total}`));if(p.page<p.pages)host.append(button('→',()=>action(p.page+1),'small'));}
 async function exercises(){const search=field('Поиск','q',{type:'search',placeholder:'Название упражнения…'}),difficulty=selectField('Уровень','difficulty',[['','Все уровни'],...Object.entries(levels)]),muscles=selectField('Мышцы','muscles',[['','Все группы'],...(await api('/meta/muscles')).map(m=>[m.slug,m.name])]);content.replaceChildren(h('div',{class:'section-top'},h('h2',{},'УПРАЖНЕНИЯ'),button('Создать',()=>exerciseForm(),'sticker','plus')),h('div',{class:'form-grid'},search,difficulty,muscles),h('br'),exerciseTable,exercisePagination);let timer;search.addEventListener('input',e=>{clearTimeout(timer);timer=setTimeout(()=>{exerciseQuery=e.target.value;exercisePage=1;loadExercises();},300);});difficulty.addEventListener('change',e=>{exerciseDifficulty=e.target.value;exercisePage=1;loadExercises();});muscles.addEventListener('change',e=>{exerciseMuscle=e.target.value;exercisePage=1;loadExercises();});await loadExercises();}
 async function dictionaryForm(type,item,refresh){const b=item||{},form=h('form',{class:'stack'},field('Название','name',{value:b.name||'',required:true,minlength:2,maxlength:60}),field('Slug','slug',{value:b.slug||'',required:true,pattern:'[a-z0-9-]{2,40}'}),h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn primary'},'Сохранить'));if(!b.id)form.elements.name.addEventListener('input',()=>form.elements.slug.value=slugify(form.elements.name.value).slice(0,40));const d=modal(b.id?'Редактируем справочник':'Добавляем запись',form);bindValidation(form);form.addEventListener('submit',async e=>{e.preventDefault();try{await api('/admin/'+type+(b.id?'/'+b.id:''),{method:b.id?'PUT':'POST',body:Object.fromEntries(new FormData(form))});d.close();toast('Запись сохранена');refresh();}catch(error){formError(form,error);}});}
 async function dictionaries(){content.replaceChildren(h('h2',{},'СПРАВОЧНИКИ'),h('br'));const grid=h('div',{class:'grid-2'});content.append(grid);for(const [type,title] of [['muscles','Группы мышц'],['equipment','Оборудование']]){const list=h('div'),search=field('Поиск','search-'+type,{type:'search',placeholder:'Название или slug…'}),card=h('section',{class:'card'},h('div',{class:'spread'},h('h3',{},title),button('+',()=>dictionaryForm(type,null,refresh),'small sticker')),h('br'),search,list);grid.append(card);let items=[];function draw(){const q=search.querySelector('input').value.toLowerCase();list.replaceChildren(...items.filter(x=>(x.name+' '+x.slug).toLowerCase().includes(q)).map(item=>h('div',{class:'dictionary-row'},h('div',{},h('strong',{},item.name),h('small',{},item.slug)),h('div',{class:'row'},h('button',{type:'button',class:'icon-btn','aria-label':'Изменить '+item.name,onClick:()=>dictionaryForm(type,item,refresh)},icon('edit')),h('button',{type:'button',class:'icon-btn','aria-label':'Удалить '+item.name,onClick:async()=>{if(await confirmAction('Удалить «'+item.name+'» из справочника?'))try{await api('/admin/'+type+'/'+item.id,{method:'DELETE'});toast('Запись удалена');refresh();}catch(error){toast(error.message,'error');}}},icon('trash'))))));}async function refresh(){try{items=await api('/admin/'+type);draw();}catch(error){showError(list,error,refresh);}}search.addEventListener('input',draw);await refresh();}}
 async function users(){let page=1,request=0;const search=field('Поиск','q',{type:'search',placeholder:'Имя или email…'}),role=selectField('Роль','role',[['','Все'],['user','Участники'],['admin','Администраторы']]),list=h('div'),pagination=h('div',{class:'pagination'});content.replaceChildren(h('h2',{},'ПОЛЬЗОВАТЕЛИ'),h('br'),h('div',{class:'form-grid'},search,role),h('br'),list,pagination);async function load(){const id=++request;skeleton(list,1);try{const data=await api('/admin/users?page='+page+'&q='+encodeURIComponent(search.querySelector('input').value)+'&role='+role.querySelector('select').value);if(id!==request)return;list.removeAttribute('aria-busy');list.replaceChildren(renderTable([['username','Имя'],['email','Email'],['role','Роль'],['created_at','Регистрация',date],['workout_count','Тренировки']],data.items,row=>row.id===user.id?h('span',{class:'chip'},'Это ты'):h('div',{class:'row'},button('Сменить роль',async()=>{if(await confirmAction('Изменить роль пользователя '+row.username+'?', 'Изменить'))try{await api('/admin/users/'+row.id+'/role',{method:'PATCH',body:{role:row.role==='admin'?'user':'admin'}});toast('Роль обновлена');load();}catch(error){toast(error.message,'error');}},'small'),button('Удалить',async()=>{if(await confirmAction('Удалить аккаунт '+row.email+' и все его тренировки?'))try{await api('/admin/users/'+row.id,{method:'DELETE'});toast('Аккаунт удалён');load();}catch(error){toast(error.message,'error');}},'small'))));paginate(pagination,data.pagination,p=>{page=p;load();});}catch(error){showError(list,error,load);}}let timer;search.addEventListener('input',()=>{clearTimeout(timer);timer=setTimeout(()=>{page=1;load();},300);});role.addEventListener('change',()=>{page=1;load();});await load();}
 try{if(page==='admin/exercises')await exercises();else if(page==='admin/users')await users();else if(page==='admin/dictionaries')await dictionaries();else await dashboard();}catch(error){showError(content,error);}
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\diary.js

```js
import { init } from '../app.js';
import { requireUser } from '../auth.js';
import { api } from '../api.js';
import { $,h,icon,button,heading,empty,skeleton,showError,toast,modal,confirmAction,money,date,today,pluralize } from '../ui.js';
import { workoutEditor } from '../workout-editor.js';
await init();
if(await requireUser()){
 let month=new Date(),items=[];
 const list=h('div',{class:'stack'}),label=h('span'),calendar=h('input',{type:'month',value:today().slice(0,7),class:'calendar-pop','aria-label':'Выбрать месяц'});
 const controls=h('div',{class:'row'},h('div',{class:'month-control'},button('←',()=>changeMonth(-1),'small'),label,button('→',()=>changeMonth(1),'small')),calendar);
 $('#main').replaceChildren(heading('Каждая тренировка имеет значение','ДНЕВНИК',button('Новая тренировка',()=>workoutEditor(null,load),'sticker','plus')),h('div',{class:'spread'},controls,h('span',{class:'section-kicker'},'твоя история силы')),h('br'),list);
 function changeMonth(delta){month=new Date(month.getFullYear(),month.getMonth()+delta,1);calendar.value=month.getFullYear()+'-'+String(month.getMonth()+1).padStart(2,'0');load();}
 calendar.addEventListener('change',()=>{if(calendar.value){month=new Date(calendar.value+'-01T12:00:00');load();}});
 async function view(id){try{const w=await api('/workouts/'+id);const body=h('div',{class:'stack'},h('p',{},date(w.performed_at)+' · '+(w.duration_min||'—')+' мин'),w.notes?h('p',{},w.notes):null,w.exercises.map(ex=>h('section',{},h('h3',{},ex.title),h('div',{class:'readonly-sets'},ex.sets.map((s,i)=>h('p',{},`${i+1}. ${money(s.weight_kg)} кг × ${s.reps} · RPE ${s.rpe||'—'}${s.is_warmup?' · разминка':''}`))))),button('Редактировать',()=>{d.close();workoutEditor(w,load);},'sticker','edit'));const d=modal(w.title,body);}catch(error){toast(error.message,'error');}}
 async function remove(w){if(!await confirmAction('Удалить «'+w.title+'»? Подходы тоже будут удалены.'))return;const before=items;items=items.filter(x=>x.id!==w.id);render();try{await api('/workouts/'+w.id,{method:'DELETE'});toast('Тренировка удалена');}catch(error){items=before;render();toast(error.message,'error');}}
 function render(){list.replaceChildren(...items.map(w=>{const d=new Date(w.performed_at);return h('article',{class:'workout-card'},h('div',{class:'workout-date'},h('strong',{},d.getDate()),d.toLocaleDateString('ru-RU',{month:'short'})),h('div',{},h('h3',{},w.title),h('div',{class:'workout-stats'},h('span',{},(w.duration_min||'—')+' мин'),h('span',{},pluralize(w.exercise_count)),h('span',{},money(w.volume)+' кг')),h('div',{class:'row'},w.exercise_titles.slice(0,3).map(title=>h('span',{class:'chip'},title)),w.exercise_titles.length>3?h('span',{class:'chip'},'+'+(w.exercise_titles.length-3)):null)),h('div',{class:'row'},button('Открыть',()=>view(w.id),'small'),h('button',{type:'button',class:'icon-btn','aria-label':'Дублировать тренировку',onClick:async()=>{try{await api('/workouts/'+w.id+'/duplicate',{method:'POST'});month=new Date();toast('Копия добавлена на сегодня');load();}catch(error){toast(error.message,'error');}}},icon('copy')),h('button',{type:'button',class:'icon-btn','aria-label':'Удалить тренировку',onClick:()=>remove(w)},icon('trash'))));}));if(!items.length)list.append(empty('Здесь начинается твоя история','В этом месяце пока нет тренировок. Добавим первую?',button('Создать тренировку',()=>workoutEditor(null,load),'sticker','plus')));}
 async function load(){label.textContent=month.toLocaleDateString('ru-RU',{month:'long',year:'numeric'});calendar.value=month.getFullYear()+'-'+String(month.getMonth()+1).padStart(2,'0');skeleton(list,2);const from=calendar.value+'-01',last=new Date(month.getFullYear(),month.getMonth()+1,0).getDate();try{items=await api('/workouts?from='+from+'&to='+calendar.value+'-'+last);list.removeAttribute('aria-busy');render();}catch(error){showError(list,error,load);}}
 await load();
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\error.js

```js
import { init } from '../app.js';
import { $,h,icon,link,button } from '../ui.js';
await init();const page=document.body.dataset.page;
const [title,message,glyph]=page==='403'?['Здесь только для своих','Эта часть HappyFit доступна администраторам.','lock']:page==='500'?['Кажется, мы потянули мышцу','Небольшой перерыв — и снова в деле. Попробуй обновить страницу.','bolt']:['Эта страница ушла на пробежку','А мы остались здесь. Вернёмся к твоим тренировкам?','shoe'];
$('#main').className='wrap error-page';$('#main').replaceChildren(h('div',{class:'error-number','aria-hidden':'true'},page),icon(glyph),h('h1',{},title),h('p',{},message),h('div',{class:'row'},link('На главную','/','sticker'),page==='500'?button('Попробовать снова',()=>location.reload()):link(page==='403'?'Войти':'В каталог',page==='403'?'/login.html':'/exercises.html')));

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\exercise.js

```js
import { init } from '../app.js';
import { api } from '../api.js';
import { user } from '../auth.js';
import { $,h,icon,button,link,levels,showError,date,money } from '../ui.js';
import { addToWorkout } from '../workout-editor.js';
import { lineChart } from '../charts.js';
await init();const params=new URLSearchParams(location.search),slug=params.get('slug')||params.get('id');
async function load(){try{
 const ex=await api('/exercises/'+encodeURIComponent(slug||''));document.title=ex.title+' — HappyFit';
 const video=h('div',{class:'video-box'}),isPlaceholder=new URL(ex.vk_video_url).searchParams.get('id')==='0000';
 const loadVideo=()=>{video.replaceChildren(h('iframe',{src:ex.vk_video_url,title:'Видео: '+ex.title,allow:'autoplay; encrypted-media; fullscreen; picture-in-picture',allowfullscreen:true,referrerpolicy:'strict-origin-when-cross-origin'}));};
 const direct='https://vk.com/video'+new URL(ex.vk_video_url).searchParams.get('oid')+'_'+new URL(ex.vk_video_url).searchParams.get('id');
 video.append(h('img',{src:ex.thumbnail_url||'/assets/workout.svg',alt:ex.title}),h('div',{class:'video-overlay'},isPlaceholder?h('span',{class:'play','aria-hidden':'true'},icon('play')):h('button',{type:'button',class:'play','aria-label':'Смотреть видео',onClick:loadVideo},icon('play')),h('strong',{},isPlaceholder?'Видео скоро появится':'Техника в движении'),h('p',{},isPlaceholder?'В демо используется placeholder. Администратор может добавить VK-видео.':'Нажми play. Если плеер недоступен — открой видео на VK.'),h('a',{href:direct,target:'_blank',rel:'noopener noreferrer',class:'text-link'},'Видео на vk.com ↗')));
 const fav=button(ex.is_favorite?'В избранном':'В избранное',async()=>{if(!user){location.href='/login.html?next='+encodeURIComponent(location.pathname+location.search);return;}const before=ex.is_favorite;ex.is_favorite=!before;updateFav();fav.disabled=true;try{await api('/exercises/'+ex.id+'/favorite',{method:before?'DELETE':'POST'});}catch(error){ex.is_favorite=before;updateFav();const {toast}=await import('../ui.js');toast(error.message,'error');}finally{fav.disabled=false;}},'ghost','heart');
 function updateFav(){fav.replaceChildren(icon('heart'),ex.is_favorite?'В избранном':'В избранное');fav.setAttribute('aria-pressed',String(ex.is_favorite));}updateFav();
 const personal=h('div',{class:'stack'});
 const sidebar=h('aside',{class:'exercise-sidebar'},h('div',{class:'eyebrow'},'Паспорт движения'),h('div',{},h('h3',{},'Что работает'),h('p',{class:'muted'},'Основные мышцы'),h('div',{class:'row'},ex.muscles.filter(m=>m.is_primary).map(m=>h('span',{class:'chip'},m.name))),ex.muscles.some(m=>!m.is_primary)?h('div',{},h('p',{class:'muted'},'Также участвуют'),h('div',{class:'row'},ex.muscles.filter(m=>!m.is_primary).map(m=>h('span',{class:'chip'},m.name)))):null),h('div',{},h('h3',{},'Оборудование'),h('div',{class:'row'},ex.equipment.map(e=>h('span',{class:'chip'},e.name)))),h('p',{},'Инструкция · '+Math.round((ex.duration_sec||60)/60)+' мин'),fav,button('Добавить в тренировку',()=>{if(!user)location.href='/login.html?next='+encodeURIComponent(location.pathname+location.search);else addToWorkout(ex);},'primary','plus'));
 $('#main').replaceChildren(h('div',{class:'reading-progress'}),h('div',{class:'row'},link('Назад в каталог','/exercises.html','small','back'),h('span',{class:'chip'},'Каталог / '+ex.title)),h('div',{class:'exercise-detail'},h('article',{},h('h1',{},ex.title),h('span',{class:'badge '+ex.difficulty},levels[ex.difficulty]),video,h('p',{class:'video-fallback'},'Плеер не открылся? ',h('a',{href:direct,target:'_blank',rel:'noopener noreferrer',class:'text-link'},'Посмотреть на VK ↗')),h('p',{},ex.description),h('h2',{},'Техника выполнения'),h('ol',{class:'technique'},(ex.technique||'').split('\n').filter(Boolean).map(s=>h('li',{},s))),personal),sidebar));
 if(user){const [history,records]=await Promise.all([api('/progress/exercise/'+ex.id),api('/progress/records')]);const record=records.find(r=>r.exercise_id===ex.id);if(record)personal.append(h('div',{class:'record-card'},h('div',{class:'eyebrow'},'Твой личный рекорд'),h('h3',{},money(record.best_weight)+' кг'),h('p',{},'Расчётный 1RM: '+money(record.best_1rm)+' кг · '+date(record.achieved_at))));if(history.length){personal.append(h('div',{class:'chart-box'},h('h3',{},'Твоя история'),lineChart(history)));sidebar.append(h('small',{},'Средний объём за тренировку: '+money(history.reduce((s,x)=>s+Number(x.volume),0)/history.length)+' кг'));}}
 }catch(error){if(error.status===404)$('#main').replaceChildren(h('div',{class:'error-page'},h('div',{class:'error-number'},'404'),h('h1',{},'Такое движение не нашлось'),link('Вернуться в каталог','/exercises.html','sticker')));else showError($('#main'),error,load);}}
await load();

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\exercises.js

```js
import { init } from '../app.js';
import { api } from '../api.js';
import { $,h,icon,heading,field,button,exerciseCard,levels,pluralize,skeleton,showError,empty } from '../ui.js';
await init();
const params=new URLSearchParams(location.search);let page=Math.max(1,Math.floor(Number(params.get('page'))||1));let request=0;
const results=h('div',{class:'grid-3'}),count=h('span',{class:'muted','aria-live':'polite'},'Ищем твоё движение…'),pagination=h('div',{class:'pagination'});
const filterForm=h('form',{class:'stack'}),drawer=h('aside',{class:'filters',id:'filters','aria-label':'Фильтры каталога'}),backdrop=h('div',{class:'drawer-backdrop'});
const filterTrigger=button('Фильтры',()=>toggleFilters(true),'ghost filter-toggle','filter');filterTrigger.setAttribute('aria-controls','filters');filterTrigger.setAttribute('aria-expanded','false');
function toggleFilters(open){drawer.classList.toggle('open',open);backdrop.classList.toggle('open',open);filterTrigger.setAttribute('aria-expanded',String(open));if(open){drawer.querySelector('button,input')?.focus();document.body.classList.add('body-locked');}else{document.body.classList.remove('body-locked');filterTrigger.focus();}}
backdrop.addEventListener('click',()=>toggleFilters(false));document.addEventListener('keydown',e=>{if(e.key==='Escape' && drawer.classList.contains('open'))toggleFilters(false);if(e.key==='Tab' && drawer.classList.contains('open')){const list=Array.from(drawer.querySelectorAll('button,input'));if(e.shiftKey && document.activeElement===list[0]){e.preventDefault();list.at(-1).focus();}else if(!e.shiftKey && document.activeElement===list.at(-1)){e.preventDefault();list[0].focus();}}});
const search=field('Найти упражнение','q',{type:'search',placeholder:'Название упражнения…',value:params.get('q')||'',maxlength:150});search.classList.add('search-box');search.append(h('button',{type:'button',class:'search-clear','aria-label':'Очистить поиск',onClick:()=>{filterForm.elements.q.value='';page=1;load();}},'×'));
const reset=button('Сбросить фильтры',()=>{filterForm.reset();filterForm.querySelectorAll('[checked]').forEach(n=>n.checked=false);filterForm.elements.q.value='';page=1;params.delete('favorites');load();},'small');
drawer.append(h('div',{class:'spread'},h('h3',{},'Твой выбор'),h('button',{type:'button',class:'icon-btn filter-close','aria-label':'Закрыть фильтры',onClick:()=>toggleFilters(false)},icon('close'))),filterForm);filterForm.append(search);
const sort=h('select',{class:'sort-select','aria-label':'Сортировка'},[['new','Сначала новые'],['popular','Популярные'],['alpha','По алфавиту']].map(([value,label])=>h('option',{value,selected:params.get('sort')===value},label)));
const favorite=h('label',{class:'check-chip'},h('input',{type:'checkbox',name:'favorites',checked:params.get('favorites')==='true'}),h('span',{},'♥ Избранное'));
$('#main').replaceChildren(heading('Библиотека движения','УПРАЖНЕНИЯ',h('span',{class:'section-kicker'},'найди своё ↙')),h('div',{class:'catalog-layout'},drawer,h('section',{class:'catalog-results'},h('div',{class:'spread'},count,h('div',{class:'row'},filterTrigger,sort)),results,pagination)),backdrop);
function group(name,label,items){const selected=(params.get(name)||'').split(',');return h('fieldset',{class:'filter-group'},h('legend',{},label),h('div',{class:'row'},items.map(([value,title])=>h('label',{class:'check-chip'},h('input',{type:'checkbox',name,value,checked:selected.includes(value)}),h('span',{},title)))));}
try{
 const [muscles,equipment]=await Promise.all([api('/meta/muscles'),api('/meta/equipment')]);
 filterForm.append(group('muscles','Группа мышц',muscles.map(x=>[x.slug,x.name])),group('equipment','Оборудование',equipment.map(x=>[x.slug,x.name])),group('difficulty','Твой уровень',Object.entries(levels)),favorite,reset);
}catch(error){showError(results,error);}
let timeout;
filterForm.addEventListener('submit',e=>{e.preventDefault();page=1;load();});filterForm.addEventListener('change',()=>{page=1;load();});filterForm.elements.q.addEventListener('input',()=>{clearTimeout(timeout);timeout=setTimeout(()=>{page=1;load();},300);});sort.addEventListener('change',()=>{page=1;load();});
function makeParams(){const data=new FormData(filterForm),p=new URLSearchParams();for(const key of ['muscles','equipment','difficulty']){const values=data.getAll(key);if(values.length)p.set(key,values.join(','));}if(data.get('q')?.trim())p.set('q',data.get('q').trim());if(data.get('favorites'))p.set('favorites','true');p.set('sort',sort.value);p.set('page',String(page));return p;}
async function load(append=false,fromHistory=false){
 const id=++request,p=makeParams();if(!fromHistory)history.replaceState(null,'','?'+p);
 reset.hidden=!Array.from(p.keys()).some(k=>!['sort','page'].includes(k));
 if(!append)skeleton(results,6);pagination.replaceChildren();
 try{const data=await api('/exercises?'+p);if(id!==request)return;results.removeAttribute('aria-busy');count.textContent='Найдено: '+pluralize(data.pagination.total);
  if(!append)results.replaceChildren();if(data.items.length)results.append(...data.items.map(exerciseCard));else results.append(empty('Пока ни одного совпадения','Попробуй другую группу мышц или убери пару фильтров.',button('Сбросить фильтры',()=>reset.click(),'sticker')));
  const {pages}=data.pagination;if(page>1)pagination.append(button('Назад',()=>{page--;load();},'small','back'));if(pages)pagination.append(h('span',{},`${page} / ${pages}`));if(page<pages){pagination.append(button('Далее',()=>{page++;load();},'small desktop-page','arrow'));pagination.append(button('Показать ещё',()=>{page++;load(true);},'small sticker mobile-page','plus'));}
 }catch(error){if(id===request)showError(results,error,()=>load());}
}
await load();
addEventListener('popstate',()=>location.reload());

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\home.js

```js
import { init } from '../app.js';
import { api } from '../api.js';
import { $,h,icon,exerciseCard,skeleton,showError } from '../ui.js';
$('#hero-smile').append(icon('smile','smile-inline'));$('#hero-arrow').append(icon('back'));$('#hero-doodle').append(icon('spark','hero-doodle'));
const benefits=[['dumbbell','28 движений.\nБесконечно возможностей.','От первого приседа до нового рекорда. Каталог, который растёт вместе с тобой.'],['play','Сначала техника.','Видеоинструкции и понятные шаги.'],['diary','Твой умный дневник','Подходы, повторы, маленькие победы.'],['chart','Прогресс на виду','Результат, который можно увидеть.'],['medal','Рекорды — твои','Соревнуйся только со вчерашним собой.'],['smile','Хорошие привычки.\nБесплатно навсегда.','Без подписки и лишних сложностей. Просто ты и движение.']];
$('#benefits').replaceChildren(...benefits.map(([glyph,title,description])=>h('article',{class:'bento-card'},icon(glyph),h('div',{},h('h3',{},title),h('p',{},description)))));
async function load(){skeleton($('#preview'));try{const data=await api('/exercises?sort=popular&limit=6');$('#preview').removeAttribute('aria-busy');$('#preview').replaceChildren(...data.items.map(exerciseCard));}catch(error){showError($('#preview'),error,load);}}
await init();await load();
const scroller=$('#preview');let start,x,drag=false;
scroller.addEventListener('pointerdown',e=>{if(e.pointerType==='touch')return;start=e.clientX;x=scroller.scrollLeft;drag=false;});
scroller.addEventListener('pointermove',e=>{if(start==null || !e.buttons)return;if(Math.abs(e.clientX-start)>8){drag=true;scroller.scrollLeft=x-(e.clientX-start);}});
scroller.addEventListener('pointerup',()=>start=null);scroller.addEventListener('click',e=>{if(drag){e.preventDefault();drag=false;}},true);scroller.addEventListener('dragstart',e=>e.preventDefault());

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\login.js

```js
import { init } from '../app.js';
import { api } from '../api.js';
import { safeNext } from '../auth.js';
import { $,h,icon,field,button } from '../ui.js';
import { bindValidation,passwordMeter,formError } from '../validators.js';
await init();const register=document.body.dataset.page==='register';
const form=h('form',{},register?field('Как тебя зовут?','username',{required:true,minlength:3,maxlength:60,autocomplete:'nickname'}):null,field('Email','email',{type:'email',required:true,maxlength:255,autocomplete:'email'}),field('Пароль','password',{type:'password',required:true,minlength:register?8:1,maxlength:72,autocomplete:register?'new-password':'current-password'}),register?h('div',{class:'password-meter',role:'status'}):null,register?field('Повтори пароль','password_confirm',{type:'password',required:true,minlength:8,autocomplete:'new-password'}):null,h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn primary'},register?'Создать аккаунт':'Войти в HappyFit',icon('arrow')));
$('#main').className='wrap auth-page';$('#main').replaceChildren(h('div',{class:'auth-art'},h('h1',{},register?'НАЧНЁМ\nИСТОРИЮ?':'СНОВА\nВ ДЕЛЕ.'),h('p',{},'Пусть движение станет любимой частью твоего дня.'),icon('smile')),h('section',{class:'auth-card'},h('div',{class:'eyebrow'},'Клуб хорошего настроения'),h('h2',{},register?'Твой первый шаг':'С возвращением!'),h('p',{},register?'Создай аккаунт и двигайся в своём ритме.':'Твои тренировки уже ждут тебя.'),form,h('div',{class:'auth-switch'},register?'Уже с нами? ':'Ещё нет аккаунта? ',h('a',{href:register?'/login.html':'/register.html'},register?'Войти':'Присоединиться'))));
bindValidation(form);if(register)passwordMeter(form.elements.password,form.querySelector('.password-meter'));
form.addEventListener('submit',async event=>{event.preventDefault();const data=Object.fromEntries(new FormData(form));if(register && data.password!==data.password_confirm)return formError(form,{message:'Пароли не совпадают',fields:{password_confirm:'Повторите пароль точно'}});const submit=form.querySelector('[type=submit]');submit.disabled=true;try{await api('/auth/'+(register?'register':'login'),{method:'POST',body:data},false);location.href=safeNext(new URLSearchParams(location.search).get('next'));}catch(error){formError(form,error);}finally{submit.disabled=false;}});

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\profile.js

```js
import { init } from '../app.js';
import { requireUser } from '../auth.js';
import { api } from '../api.js';
import { $,h,heading,field,button,toast,modal,confirmAction } from '../ui.js';
import { bindValidation,formError,passwordMeter } from '../validators.js';
await init();const user=await requireUser();
if(user){
 const avatar=user.avatar_url?h('img',{class:'profile-avatar',src:user.avatar_url,alt:'Твой аватар'}):h('div',{class:'profile-avatar','aria-label':'Аватар'},user.username.slice(0,1).toUpperCase());
 const file=h('input',{type:'file',accept:'image/jpeg,image/png,image/webp',id:'avatar-file',hidden:true});
 const avatarArea=h('div',{class:'row'},avatar,h('div',{class:'stack'},button('Обновить фото',()=>file.click(),'small'),h('small',{class:'muted'},'JPG, PNG или WebP · до 2 МБ')),file);
 const goal=h('fieldset',{class:'filter-group full'},h('legend',{},'Твоя цель'),h('div',{class:'row'},[['muscle','Набрать массу'],['fatloss','Снизить вес'],['endurance','Выносливость'],['strength','Сила']].map(([value,label])=>h('label',{class:'check-chip'},h('input',{type:'radio',name:'goal',value,checked:user.goal===value}),h('span',{},label)))));
 const form=h('form',{class:'stack'},h('h3',{},'Познакомимся поближе'),avatarArea,h('div',{class:'form-grid'},field('Как тебя зовут?','username',{value:user.username,required:true,minlength:3,maxlength:60}),field('Email','email',{type:'email',value:user.email,readonly:true}),h('small',{class:'muted full'},'Для смены email напишите администратору.'),goal,field('Вес, кг','body_weight',{type:'number',value:user.body_weight||'',min:20,max:500,step:'.01'}),field('Рост, см','height_cm',{type:'number',value:user.height_cm||'',min:80,max:250,step:'.01'}),field('Год рождения','birth_year',{type:'number',value:user.birth_year||'',min:1900,max:new Date().getFullYear()-10})),h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn primary'},'Сохранить профиль ↗'));
 const passForm=h('form',{class:'stack'},h('h3',{},'Новый пароль'),field('Текущий пароль','current_password',{type:'password',required:true,autocomplete:'current-password'}),field('Новый пароль','new_password',{type:'password',required:true,minlength:8,maxlength:72,autocomplete:'new-password'}),h('div',{class:'password-meter',role:'status'}),field('Повтори новый пароль','confirm_password',{type:'password',required:true,minlength:8,autocomplete:'new-password'}),h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn ghost'},'Сменить пароль'));
 const logout=button('Выйти из аккаунта',async()=>{try{await api('/auth/logout',{method:'POST'});location.href='/';}catch(error){toast(error.message,'error');}},'pink','logout');
 $('#main').replaceChildren(heading('Твой личный уголок','ПРОФИЛЬ'),h('div',{class:'two-col'},h('section',{class:'card'},form),h('div',{class:'stack'},h('section',{class:'card'},passForm),h('section',{class:'card stack'},h('h3',{},'До следующей тренировки'),h('p',{class:'muted'},'Все результаты останутся в твоём аккаунте.'),logout))));
 bindValidation(form);bindValidation(passForm);passwordMeter(passForm.elements.new_password,passForm.querySelector('.password-meter'));
 form.addEventListener('submit',async e=>{e.preventDefault();const submit=form.querySelector('[type=submit]');submit.disabled=true;try{await api('/profile',{method:'PUT',body:Object.fromEntries(new FormData(form))});toast('Профиль обновлён');}catch(error){formError(form,error);}finally{submit.disabled=false;}});
 passForm.addEventListener('submit',async e=>{e.preventDefault();const data=Object.fromEntries(new FormData(passForm));if(data.new_password!==data.confirm_password)return formError(passForm,{message:'Пароли не совпадают',fields:{confirm_password:'Повторите новый пароль точно'}});const submit=passForm.querySelector('[type=submit]');submit.disabled=true;try{await api('/profile/password',{method:'PUT',body:data});location.href='/login.html?next=/profile.html';}catch(error){formError(passForm,error);}finally{submit.disabled=false;}});
 file.addEventListener('change',async()=>{
  const selected=file.files[0];if(!selected)return;if(selected.size>2*1024*1024 || !['image/jpeg','image/png','image/webp'].includes(selected.type)){toast('Выберите JPG, PNG или WebP до 2 МБ','error');file.value='';return;}
  const url=URL.createObjectURL(selected),image=new Image();
  image.onload=()=>{
   const canvas=h('canvas',{width:512,height:512,class:'avatar-crop'}),ctx=canvas.getContext('2d');let zoom=1;
   const slider=h('input',{type:'range',min:1,max:3,step:.01,value:1,'aria-label':'Масштаб аватара'});
   function draw(){const side=Math.min(image.width,image.height)/zoom;ctx.drawImage(image,(image.width-side)/2,(image.height-side)/2,side,side,0,0,512,512);}draw();slider.addEventListener('input',()=>{zoom=Number(slider.value);draw();});
   const save=button('Сохранить фото',()=>{save.disabled=true;canvas.toBlob(async blob=>{try{const data=new FormData();data.append('avatar',blob,'avatar.webp');const result=await api('/profile/avatar',{method:'POST',body:data});const replacement=h('img',{class:'profile-avatar',src:result.avatar_url,alt:'Твой аватар'});avatarArea.querySelector('.profile-avatar').replaceWith(replacement);d.close();toast('Фото обновлено');}catch(error){toast(error.message,'error');}finally{save.disabled=false;}},'image/webp',.9);},'sticker');
   const d=modal('Твой новый аватар',h('div',{class:'stack'},canvas,h('p',{class:'muted'},'Фото обрезается по центру. Настрой масштаб.'),slider,save));d.addEventListener('close',()=>URL.revokeObjectURL(url));file.value='';
  };image.onerror=()=>{URL.revokeObjectURL(url);toast('Изображение повреждено','error');};image.src=url;
 });
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\pages\progress.js

```js
import { init } from '../app.js';
import { requireUser } from '../auth.js';
import { api } from '../api.js';
import { $,h,heading,money,date,icon,selectField,empty,link,showError } from '../ui.js';
import { barChart,lineChart,heatmap } from '../charts.js';
await init();
if(await requireUser()){
 async function load(){try{
  const [summary,records]=await Promise.all([api('/progress/summary'),api('/progress/records')]);
  const stats=h('div',{class:'stats-grid'},[['Всего тренировок',summary.total_workouts],['Дней подряд',summary.streak+' ↗'],['Объём за месяц, кг',money(summary.month_volume)],['Личных рекордов',summary.records]].map(([label,value])=>h('article',{class:'stat'},h('small',{},label),h('strong',{},value))));
  const weeks=summary.weekly.filter(w=>Number(w.volume)>0);
  const chart=h('section',{class:'chart-box'},h('div',{class:'spread'},h('h3',{},'Больше, чем вчера'),h('span',{class:'chip'},'Тоннаж · 12 недель')),weeks.length<3?empty('Прогресс любит постоянство','График появится после тренировок в трёх разных неделях.',link('В дневник','/diary.html','sticker')):barChart(summary.weekly));
  const recordGrid=h('div',{class:'grid-3'},records.map(r=>h('article',{class:'record-card'},h('div',{class:'eyebrow'},'Личный рекорд'),icon('medal'),h('h3',{},h('a',{href:'/exercise.html?slug='+encodeURIComponent(r.slug)},r.title)),h('strong',{},money(r.best_weight)+' кг'),h('p',{},'Расчётный 1RM · '+money(r.best_1rm)+' кг'),h('small',{class:'muted'},date(r.achieved_at)))));
  if(!records.length)recordGrid.append(empty('Медали ещё впереди','Запиши первый рабочий подход — он станет твоим первым рекордом.',link('Создать тренировку','/diary.html','sticker')));
  const line=h('div'),search=h('input',{type:'search',class:'input',placeholder:'Найти упражнение с историей…','aria-label':'Поиск упражнения с историей'}),selector=selectField('Динамика рабочего веса','exercise',records.map(r=>[r.exercise_id,r.title]));
  const dynamic=h('section',{class:'chart-box'},h('h3',{},'Каждый килограмм — победа'),h('div',{class:'form-grid'},search,selector),line);
  let request=0;
  async function draw(){const id=selector.querySelector('select').value;if(!id){line.replaceChildren(h('p',{class:'muted'},'Нет упражнений с историей.'));return;}const token=++request;try{const data=await api('/progress/exercise/'+id);if(token===request)line.replaceChildren(lineChart(data));}catch(error){showError(line,error,draw);}}
  selector.addEventListener('change',draw);search.addEventListener('input',()=>{const q=search.value.toLocaleLowerCase('ru');const s=selector.querySelector('select');s.replaceChildren(...records.filter(r=>r.title.toLocaleLowerCase('ru').includes(q)).map(r=>h('option',{value:r.exercise_id},r.title)));draw();});
  $('#main').replaceChildren(heading('Вчера, сегодня, сильнее','ТВОЙ ПРОГРЕСС',h('span',{class:'section-kicker'},'маленькие шаги → большие ты')),stats,chart,h('section',{class:'section'},h('div',{class:'section-top'},h('h2',{},'ТВОИ РЕКОРДЫ'),h('span',{class:'chip'},'Формула Эпли · без разминки')),recordGrid),dynamic,h('section',{class:'chart-box'},h('div',{class:'spread'},h('h3',{},'Ритм твоего движения'),h('span',{class:'chip'},'90 дней')),heatmap(summary.dates),h('p',{class:'muted'},summary.favorite_muscle?'Чаще всего ты тренируешь: '+summary.favorite_muscle+'.':'Всё начинается с первой тренировки.')));
  await draw();
 }catch(error){showError($('#main'),error,load);}}
 await load();
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\ui.js

```js
const ns='http://www.w3.org/2000/svg';
const paths={arrow:'M4 12h16m-6-6 6 6-6 6',back:'M20 12H4m6-6-6 6 6 6',plus:'M12 4v16M4 12h16',close:'m6 6 12 12M18 6 6 18',heart:'M20.8 5.6a5.5 5.5 0 0 0-7.8 0L12 6.7l-1.1-1.1a5.5 5.5 0 0 0-7.8 7.8L12 22l8.8-8.6a5.5 5.5 0 0 0 0-7.8Z',play:'m9 5 11 7-11 7Z',home:'m3 10 9-7 9 7M5 9v12h5v-7h4v7h5V9',grid:'M3 3h7v7H3zM14 3h7v7h-7zM3 14h7v7H3zM14 14h7v7h-7z',diary:'M5 3h14v19H5zM9 1v4M15 1v4M8 10h8M8 14h8M8 18h5',chart:'M3 3v18h18M7 16l5-7 4 3 5-8',user:'M16 7a4 4 0 1 1-8 0 4 4 0 0 1 8 0M4 21v-2a8 8 0 0 1 16 0v2',smile:'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0M7 14q5 8 10 0M8 8h.1M16 8h.1',dumbbell:'M2 8v8M6 5v14M18 5v14M22 8v8M6 12h12',bolt:'m13 2-9 12h7l-1 8 10-13h-7l1-7Z',medal:'m7 2 5 8 5-8M4 2l5 9m11-9-5 9M18 16a6 6 0 1 1-12 0 6 6 0 0 1 12 0m-6-3v6m-3-3h6',check:'m4 12 5 5L20 6',trash:'M3 6h18M9 6V3h6v3M5 6l1 15h12l1-15M10 10v7m4-7v7',edit:'m15 3 6 6-12 12H3v-6L15 3Zm-3 3 6 6',copy:'M8 8h13v13H8zM16 8V3H3v13h5',filter:'M3 5h18M6 12h12M9 19h6M7 3v4m10 3v4m-5 3v4',search:'M17 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0m-2 5 6 6',up:'m5 15 7-7 7 7',down:'m5 9 7 7 7-7',clock:'M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0M12 6v6l4 2',star:'m12 2 3 6 7 1-5 5 1 8-6-4-6 4 1-8-5-5 7-1 3-6Z',logout:'M9 3H3v18h6m5-15 6 6-6 6M8 12h12',lock:'M5 10h14v12H5zM8 10V6a4 4 0 0 1 8 0v4',spark:'m12 1 2 8 8 3-8 2-2 9-3-9-8-2 8-3 3-8Z',shoe:'M3 7h6l2 6 9 3 1 5H3V7Zm8 6 4-3M6 17h5'};
export function svg(tag,attrs={},children=[]) {const e=document.createElementNS(ns,tag);for(const [k,v] of Object.entries(attrs)) e.setAttribute(k,v);for(const c of children) e.append(c);return e;}
export function icon(name,cls='') {return svg('svg',{viewBox:'0 0 24 24',fill:'none',stroke:'currentColor','stroke-width':1.8,'stroke-linecap':'round','stroke-linejoin':'round','aria-hidden':'true',class:cls},[svg('path',{d:paths[name]||paths.smile})]);}
export function h(tag,attrs={},...children) {
 const node=document.createElement(tag);
 for(const [key,value] of Object.entries(attrs)) {
  if(value==null || value===false) continue;
  if(key.startsWith('on')) node.addEventListener(key.slice(2).toLowerCase(),value);
  else if(key==='class') node.className=value;
  else if(key==='text') node.textContent=value;
  else if(key==='checked' || key==='disabled' || key==='selected' || key==='hidden') node[key]=!!value;
  else node.setAttribute(key,String(value));
 }
 for(const child of children.flat(Infinity)) if(child!=null && child!==false) node.append(child instanceof Node?child:document.createTextNode(String(child)));
 return node;
}
export const $=selector=>document.querySelector(selector);
export const money=value=>new Intl.NumberFormat('ru-RU',{maximumFractionDigits:1}).format(Number(value)||0);
export const date=value=>new Intl.DateTimeFormat('ru-RU',{day:'numeric',month:'short',year:'numeric'}).format(new Date(value));
export const today=()=>new Date().toLocaleDateString('en-CA',{timeZone:'Asia/Yekaterinburg'});
const plural=new Intl.PluralRules('ru');
export const pluralize=(n,forms=['упражнение','упражнения','упражнений'])=>`${n} ${forms[{one:0,few:1,many:2,other:2}[plural.select(n)]]}`;
export const levels={beginner:'Начальный',intermediate:'Средний',advanced:'Продвинутый'};
export function button(label,action,kind='ghost',glyph) {return h('button',{type:'button',class:'btn '+kind,onClick:action},glyph?icon(glyph):null,label);}
export function link(label,href,kind='ghost',glyph='arrow') {return h('a',{href,class:'btn '+kind},label,glyph?icon(glyph):null);}
export function field(label,name,options={}) {
 const {type='text',value='',...rest}=options;
 const input=type==='textarea'?h('textarea',{name,...rest},value):h('input',{name,type,value,...rest});
 input.id=rest.id || 'f-'+name.replaceAll('.','-');
 const error=h('span',{class:'field-error',id:input.id+'-error'});input.setAttribute('aria-describedby',error.id);
 return h('label',{class:'field'},h('span',{},label),input,error);
}
export function selectField(label,name,items,value='',attrs={}) {
 return h('label',{class:'field'},h('span',{},label),h('select',{name,...attrs},items.map(([v,t])=>h('option',{value:v,selected:String(v)===String(value)},t))),h('span',{class:'field-error'}));
}
export function toast(message,type='success') {
 let host=$('.toasts');if(!host){host=h('div',{class:'toasts','aria-live':'polite','aria-relevant':'additions'});document.body.append(host);}
 if(host.children.length>=3) host.firstElementChild.remove();
 const item=h('div',{class:'toast '+type},h('span',{},message),h('button',{type:'button','aria-label':'Закрыть уведомление',onClick:()=>item.remove()},'×'));
 host.append(item);setTimeout(()=>item.remove(),4000);
}
export function modal(title,body) {
 const previous=document.activeElement;
 const dialog=h('dialog',{class:'modal','aria-modal':'true','aria-labelledby':'modal-title'},h('div',{class:'modal-head'},h('h2',{id:'modal-title'},title),h('button',{type:'button',class:'icon-btn','aria-label':'Закрыть',onClick:()=>dialog.close()},icon('close'))),h('div',{class:'modal-body'},body));
 dialog.addEventListener('click',event=>{if(event.target===dialog){const r=dialog.getBoundingClientRect();if(event.clientX<r.left || event.clientX>r.right || event.clientY<r.top || event.clientY>r.bottom) dialog.close();}});
 dialog.addEventListener('close',()=>{dialog.remove();if(!document.querySelector('dialog[open]')) document.body.classList.remove('body-locked');previous?.focus();});
 document.body.append(dialog);document.body.classList.add('body-locked');dialog.showModal();return dialog;
}
export function confirmAction(message,action) {
 return new Promise(resolve=>{let accepted=false;const d=modal('Подтвердим?',h('div',{class:'stack'},h('p',{},message),h('div',{class:'row'},button('Отмена',()=>d.close()),button(action||'Удалить',()=>{accepted=true;d.close();},'pink'))));d.addEventListener('close',()=>resolve(accepted));});
}
export function empty(title,description,cta) {return h('div',{class:'empty'},icon('dumbbell'),h('h3',{},title),h('p',{},description),cta);}
export function skeleton(host,count=3) {host.replaceChildren(...Array.from({length:count},()=>h('div',{class:'skeleton','aria-hidden':'true'})));host.setAttribute('aria-busy','true');}
export function showError(host,error,retry) {host.removeAttribute('aria-busy');host.replaceChildren(empty('Небольшой перерыв',error.message,retry?button('Попробовать снова',retry,'sticker'):null));}
export function exerciseCard(ex) {
 const url='/exercise.html?slug='+encodeURIComponent(ex.slug);
 return h('article',{class:'exercise-card'},h('a',{class:'exercise-cover',href:url,'aria-label':'Открыть: '+ex.title},h('img',{src:ex.thumbnail_url||'/assets/workout.svg',alt:ex.title,loading:'lazy',width:600,height:390}),h('span',{class:'badge '+ex.difficulty},levels[ex.difficulty]),h('span',{class:'play'},icon('play'))),h('div',{class:'exercise-body'},h('h3',{},h('a',{href:url},ex.title)),h('div',{class:'row'},ex.muscles?.slice(0,2).map(m=>h('span',{class:'chip'},m.name))),h('div',{class:'exercise-meta'},h('span',{},ex.equipment?.[0]?.name||'Без оборудования'),h('span',{class:'row'},icon('clock'),Math.round((ex.duration_sec||60)/60)+' мин'))));
}
export function heading(kicker,title,action) {return h('div',{class:'page-heading'},h('div',{},h('div',{class:'eyebrow'},kicker),h('h1',{},title)),action);}
export function renderTable(columns,rows,actions) {
 let direction=1;let current=[...rows];const tbody=h('tbody');
 const render=()=>tbody.replaceChildren(...current.map(row=>h('tr',{},columns.map(([key,label,formatter])=>h('td',{'data-label':label},formatter?formatter(row[key],row):row[key]??'—')),actions?h('td',{'data-label':'Действия'},actions(row)):null)));
 const table=h('div',{class:'table-wrap'},h('table',{},h('thead',{},h('tr',{},columns.map(([key,label])=>h('th',{},h('button',{type:'button',onClick:()=>{current.sort((a,b)=>typeof a[key]==='number'?(a[key]-b[key])*direction:String(a[key]??'').localeCompare(String(b[key]??''),'ru')*direction);direction*=-1;render();}},label+' ↕'))),actions?h('th',{},'Действия'):null)),tbody));render();return table;
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\validators.js

```js
import { toast } from './ui.js';
export function clearErrors(form) {form.querySelectorAll('[aria-invalid]').forEach(n=>n.removeAttribute('aria-invalid'));form.querySelectorAll('.field-error,.form-error').forEach(n=>n.textContent='');}
export function formError(form,error) {
 clearErrors(form);
 for(const [name,message] of Object.entries(error.fields||{})) {
  const input=Array.from(form.elements).find(x=>x.name===name);if(!input) continue;
  input.setAttribute('aria-invalid','true');const note=input.closest('.field')?.querySelector('.field-error');if(note) note.textContent=message;
 }
 let general=form.querySelector('.form-error');if(!general){general=document.createElement('p');general.className='form-error';general.setAttribute('role','alert');form.append(general);}general.textContent=error.message;
 form.querySelector('[aria-invalid=true]')?.focus();toast(error.message,'error');
}
export function bindValidation(form) {
 form.addEventListener('focusout',event=>{const input=event.target;if(!input.validity || !input.name) return;const message=input.validity.valid?'':input.validity.valueMissing?'Заполните это поле':input.validity.typeMismatch?'Проверьте формат':input.validity.tooShort?'Недостаточно символов':'Проверьте значение';input.setAttribute('aria-invalid',message?'true':'false');const note=input.closest('.field')?.querySelector('.field-error');if(note) note.textContent=message;});
}
export function passwordMeter(input,host) {const parts=Array.from({length:3},()=>{const n=document.createElement('span');host.append(n);return n;});input.addEventListener('input',()=>{const score=Number(input.value.length>=8)+Number(/[a-zа-яё]/i.test(input.value)&&/\d/.test(input.value))+Number(input.value.length>=12);parts.forEach((p,i)=>p.classList.toggle('on',i<score));host.setAttribute('aria-label','Надёжность пароля: '+['слабая','слабая','средняя','хорошая'][score]);});}

```

## 📄 C:\Users\Саня\Desktop\упглеб\public\js\workout-editor.js

```js
import { api } from './api.js';
import { h,icon,field,button,selectField,modal,money,today,toast } from './ui.js';
import { formError,bindValidation } from './validators.js';
export async function workoutEditor(initial=null,onSaved=()=>{},extraExercise=null) {
 let catalog;
 try{catalog=(await api('/exercises?limit=50&sort=alpha')).items;}catch(error){toast(error.message,'error');return;}
 const state=(initial?.exercises||[]).map(x=>({...x,sets:x.sets.map(s=>({...s}))}));
 if(extraExercise)state.push({exercise_id:extraExercise.id,title:extraExercise.title,sets:[{weight_kg:0,reps:10,rpe:null,is_warmup:false}]});
 const list=h('div',{class:'stack'}),total=h('div',{class:'editor-total','aria-live':'polite'});
 const form=h('form',{class:'workout-editor'},h('div',{class:'form-grid'},field('Название','title',{value:initial?.title||'',required:true,minlength:3,maxlength:120,list:'workout-names'}),field('Дата','performed_at',{type:'date',value:initial?.performed_at?.slice(0,10)||today(),required:true,max:today()}),field('Длительность, мин','duration_min',{type:'number',min:0,max:1440,value:initial?.duration_min||''}),field('Заметки','notes',{type:'textarea',value:initial?.notes||'',maxlength:4000})),h('datalist',{id:'workout-names'},h('option',{value:'Пуш-день'}),h('option',{value:'Ноги + пресс'}),h('option',{value:'Всё тело'})),list);
 const picker=h('div',{class:'stack'}),search=field('Добавить упражнение','exercise_search',{type:'search',placeholder:'Поиск по каталогу…'}),choices=h('div',{class:'row'});
 let timer,searchId=0;
 function renderChoices(items){choices.replaceChildren(...items.slice(0,8).map(ex=>button(ex.title,()=>{state.push({exercise_id:ex.id,title:ex.title,sets:[{weight_kg:0,reps:10,rpe:null,is_warmup:false}]});render();},'small','plus')));}
 renderChoices(catalog);search.querySelector('input').addEventListener('input',e=>{clearTimeout(timer);timer=setTimeout(async()=>{const id=++searchId;try{const data=await api('/exercises?limit=8&q='+encodeURIComponent(e.target.value));if(id===searchId)renderChoices(data.items);}catch(error){toast(error.message,'error');}},300);});picker.append(search,choices);
 form.append(picker,total,h('p',{class:'form-error',role:'alert'}),h('button',{type:'submit',class:'btn primary'},initial?'Сохранить изменения':'Сохранить тренировку',icon('check')));
 function sum(){let volume=0,count=0;state.forEach(ex=>ex.sets.forEach(s=>{count++;if(!s.is_warmup)volume+=(Number(s.weight_kg)||0)*(Number(s.reps)||0);}));total.textContent=`Всего подходов: ${count} · Тоннаж: ${money(volume)} кг`;} 
 function move(i,delta){const j=i+delta;if(j<0 || j>=state.length)return;[state[i],state[j]]=[state[j],state[i]];render();}
 function render(){list.replaceChildren(...state.map((ex,i)=>{
  const sets=h('div');
  const block=h('section',{class:'editor-exercise',draggable:false},h('div',{class:'spread'},h('h3',{},`${i+1}. ${ex.title}`),h('div',{class:'row'},button('↑',()=>move(i,-1),'small'),button('↓',()=>move(i,1),'small'),h('button',{type:'button',class:'icon-btn','aria-label':'Удалить '+ex.title,onClick:()=>{state.splice(i,1);render();}},icon('trash')))),h('div',{class:'set-grid labels','aria-hidden':'true'},...['#','Вес, кг','Повторы','RPE','Разм.',''].map(label=>h('span',{},label))),sets,button('+ подход',()=>{ex.sets.push({...ex.sets.at(-1)||{weight_kg:0,reps:10,rpe:null,is_warmup:false}});render();},'small'));
  sets.replaceChildren(...ex.sets.map((s,j)=>h('div',{class:'set-grid'},h('span',{},j+1),...['weight_kg','reps','rpe'].map(key=>h('input',{type:'number',name:`exercises.${i}.sets.${j}.${key}`,value:s[key]??'',min:key==='weight_kg'?0:1,max:key==='weight_kg'?9999:key==='reps'?1000:10,step:key==='weight_kg'?'.25':'1',required:key!=='rpe','aria-label':key==='weight_kg'?'Вес в килограммах':key==='reps'?'Количество повторов':'RPE',onInput:e=>{s[key]=e.target.value;sum();}})),h('input',{type:'checkbox',checked:s.is_warmup,'aria-label':'Разминочный подход',onChange:e=>{s.is_warmup=e.target.checked;sum();}}),h('button',{type:'button',class:'icon-btn','aria-label':'Удалить подход',onClick:()=>{ex.sets.splice(j,1);render();}},icon('close')))));
  return block;
 }));sum();}
 render();bindValidation(form);const dialog=modal(initial?'Редактируем тренировку':'Новая тренировка',form);
 form.addEventListener('submit',async event=>{event.preventDefault();if(!state.length)return formError(form,{message:'Добавьте хотя бы одно упражнение'});const data=Object.fromEntries(new FormData(form));const payload={title:data.title,performed_at:data.performed_at,duration_min:data.duration_min,notes:data.notes,exercises:state.map(ex=>({exercise_id:ex.exercise_id,sets:ex.sets}))};const submit=form.querySelector('[type=submit]');submit.disabled=true;
  try{const saved=await api('/workouts'+(initial?'/'+initial.id:''),{method:initial?'PUT':'POST',body:payload});dialog.close();toast('Тренировка сохранена. Отличная работа!');await onSaved(saved);}catch(error){formError(form,error);}finally{submit.disabled=false;}
 });return dialog;
}
export async function addToWorkout(exercise) {
 try{
  const workouts=await api('/workouts');
  if(!workouts.length)return workoutEditor(null,()=>{},exercise);
  const select=selectField('Продолжить тренировку','workout',workouts.slice(0,20).map(w=>[w.id,w.title+' · '+new Date(w.performed_at).toLocaleDateString('ru-RU')]));
  const body=h('div',{class:'stack'},select,button('Добавить в выбранную',async()=>{try{const w=await api('/workouts/'+select.querySelector('select').value);d.close();await workoutEditor(w,()=>{},exercise);}catch(error){toast(error.message,'error');}},'sticker','plus'),button('Создать новую тренировку',()=>{d.close();workoutEditor(null,()=>{},exercise);},'ghost','plus'));
  const d=modal('Куда добавим?',body);
 }catch(error){if(error.status===401)location.href='/login.html?next='+encodeURIComponent(location.pathname+location.search);else toast(error.message,'error');}
}

```

## 📄 C:\Users\Саня\Desktop\упглеб\scripts\check.js

```js
import fs from 'node:fs/promises';
import path from 'node:path';
import { spawnSync } from 'node:child_process';
let errors=0,count=0;
async function walk(dir){for(const entry of await fs.readdir(dir,{withFileTypes:true})){const file=path.join(dir,entry.name);if(entry.isDirectory())await walk(file);else if(file.endsWith('.js')){const result=spawnSync(process.execPath,['--check',file],{encoding:'utf8'});count++;if(result.status){errors++;console.error(result.stderr);}}}}
for(const dir of ['server','public/js','scripts','tests'])await walk(dir);
console.log(`Проверены ${count} JavaScript-файлов. Ошибок: ${errors}`);process.exitCode=errors?1:0;

```

## 📄 C:\Users\Саня\Desktop\упглеб\scripts\export-source.js

```js
import fs from 'node:fs/promises';
import path from 'node:path';
const files=['package.json','.env.example','.gitignore'];
async function walk(dir){for(const entry of (await fs.readdir(dir,{withFileTypes:true})).sort((a,b)=>a.name.localeCompare(b.name))){const file=path.join(dir,entry.name);if(file.startsWith(path.join('public','uploads')))continue;if(entry.isDirectory())await walk(file);else if(/\.(js|css|sql|html|svg)$/.test(file))files.push(file);}}
for(const dir of ['server','public','scripts','tests'])await walk(dir);files.push('README.md');
const rank=file=>file==='package.json'?0:file.startsWith('.')?1:file.endsWith('schema.sql')?2:file.startsWith('server')&&!file.endsWith('seed.js')&&!file.endsWith('seed.sql')?3:file.includes('seed.')?4:file.endsWith('.css')?5:file.startsWith('public/js')?6:file.endsWith('.html')?7:file==='README.md'?10:8;
files.sort((a,b)=>rank(a)-rank(b)||a.localeCompare(b));
let output='# HappyFit — полные исходные файлы\n\nСгенерировано из текущего проекта. Секреты и загруженные файлы исключены.\n\n';
for(const file of files){const ext=path.extname(file).slice(1)||'text';output+=`## 📄 ${path.resolve(file)}\n\n\`\`\`${ext==='md'?'markdown':ext}\n${await fs.readFile(file,'utf8')}\n\`\`\`\n\n`;}
await fs.writeFile('SOURCES.md',output);console.log(`SOURCES.md: ${files.length} полных файлов`);

```

## 📄 C:\Users\Саня\Desktop\упглеб\scripts\generate-pages.js

```js
import fs from 'node:fs/promises';
const pages={
 'exercises':['Упражнения','Каталог упражнений с видео и фильтрами'],
 'exercise':['Техника упражнения','Видео, техника выполнения и история подходов'],
 'diary':['Дневник тренировок','Ваши тренировки, подходы и новые достижения'],
 'progress':['Мой прогресс','Объём тренировок, динамика и личные рекорды'],
 'profile':['Мой профиль','Настройки профиля HappyFit'],
 'login':['Вход','Войдите в HappyFit'], 'register':['Регистрация','Присоединяйтесь к HappyFit'],
 'admin/index':['Пульт управления','Панель администратора HappyFit'],
 'admin/exercises':['Упражнения · Админ','Управление каталогом HappyFit'],
 'admin/users':['Пользователи · Админ','Управление пользователями HappyFit'],
 'admin/dictionaries':['Справочники · Админ','Мышцы и оборудование HappyFit'],
 '404':['404 — потерялись?','Страница не найдена'], '403':['403 — только для своих','Недостаточно прав'], '500':['500 — небольшой перерыв','Ошибка сервера']
};
for(const [name,[title,description]] of Object.entries(pages)) {
 const module=name.startsWith('admin/')?'admin':/^\d/.test(name)?'error':name==='login'||name==='register'?'login':name;
 const html=`<!doctype html>\n<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="description" content="${description}"><meta name="theme-color" content="#C6FF3D"><title>${title} — HappyFit</title><link rel="icon" href="/assets/favicon.svg" type="image/svg+xml"><link rel="stylesheet" href="/css/base.css"><script type="module" src="/js/pages/${module}.js"></script></head><body data-page="${name}"><a class="skip" href="#main">К содержимому</a><header id="site-header" class="site-header"></header><main id="main" class="wrap page" tabindex="-1"><div class="skeleton" aria-label="Загружаем страницу"></div></main><noscript>Для работы HappyFit включите JavaScript в браузере.</noscript><footer id="site-footer" class="site-footer"></footer></body></html>\n`;
 await fs.mkdir('public/'+name.split('/').slice(0,-1).join('/'),{recursive:true});
 await fs.writeFile('public/'+name+'.html',html);
}
console.log('HTML-страницы готовы');

```

## 📄 C:\Users\Саня\Desktop\упглеб\tests\integration.test.js

```js
import 'dotenv/config';
import { test,after } from 'node:test';
import assert from 'node:assert/strict';
import request from 'supertest';
import fs from 'node:fs/promises';
import path from 'node:path';
import { app } from '../server/app.js';
import { pool } from '../server/db/pool.js';
const suffix=Date.now(),email=`test-${suffix}@happyfit.local`,email2=`test-other-${suffix}@happyfit.local`;
const agent=request.agent(app),other=request.agent(app),admin=request.agent(app);
let userId,otherId,csrf,adminCsrf,exercise,workoutId,adminExerciseId;
const tokenFrom=res=>res.headers['set-cookie']?.find(x=>x.startsWith('csrf_token='))?.split(';')[0].slice(11);
after(async()=>{
 const avatars=await pool.query('SELECT avatar_url FROM users WHERE email=ANY($1::text[])',[[email,email2]]);
 for(const row of avatars.rows)if(row.avatar_url && /^\/uploads\/[a-f0-9-]+\.(png|jpg|webp)$/.test(row.avatar_url))await fs.unlink(path.resolve('public'+row.avatar_url)).catch(()=>{});
 await pool.query('DELETE FROM users WHERE email=ANY($1::text[])',[[email,email2]]);
 if(adminExerciseId)await pool.query('DELETE FROM exercises WHERE id=$1',[adminExerciseId]);
 await pool.end();
});
test('Реальные API-сценарии PostgreSQL',async t=>{
 await t.test('HTTP, CSP и 404: корректные типы и статусы',async()=>{
  const res=await agent.get('/api/health').expect(200);csrf=tokenFrom(res);assert.ok(csrf);assert.ok(res.headers['content-security-policy'].includes('frame-src https://vk.com'));assert.ok(!res.headers['content-security-policy'].includes('unsafe-inline'));
  await agent.get('/unknown-page').expect(404).expect('Content-Type',/html/);await agent.get('/api/unknown').expect(404).expect('Content-Type',/json/);
 });
 await t.test('Регистрация и пароли: bcrypt, только хеш refresh в БД',async()=>{
  const res=await agent.post('/api/auth/register').send({email,username:'Тестовый атлет',password:'Testpass123'}).expect(201);userId=res.body.id;assert.equal(res.body.password_hash,undefined);
  const db=(await pool.query('SELECT password_hash FROM users WHERE id=$1',[userId])).rows[0];assert.ok(db.password_hash.startsWith('$2b$12$'));
  const session=(await pool.query('SELECT token_hash FROM sessions WHERE user_id=$1',[userId])).rows[0];assert.equal(session.token_hash.length,64);assert.ok(res.headers['set-cookie'].every(c=>c.includes('HttpOnly')&&c.includes('SameSite=Strict')));
  await other.get('/api/health');const second=await other.post('/api/auth/register').send({email:email2,username:'Другой атлет',password:'Testpass123'}).expect(201);otherId=second.body.id;
 });
 await t.test('Каталог: фильтры M2M, поиск, страницы и защита SQL',async()=>{
  const all=await agent.get('/api/exercises?limit=500').expect(200);assert.equal(all.body.pagination.limit,12);assert.ok(all.body.pagination.total>=28);exercise=all.body.items[0];
  const f=await agent.get('/api/exercises?muscles=chest&equipment=barbell&difficulty=intermediate').expect(200);assert.ok(f.body.items.length);assert.ok(f.body.items.every(x=>x.muscles.some(m=>m.slug==='chest')&&x.equipment.some(e=>e.slug==='barbell')));
  const injection=await agent.get('/api/exercises').query({q:"' OR 1=1; DROP TABLE users;--"}).expect(200);assert.equal(injection.body.pagination.total,0);
  const detail=await agent.get('/api/exercises/'+exercise.slug).expect(200);assert.equal(detail.body.id,exercise.id);
 });
 await t.test('Избранное: идемпотентность и изоляция пользователей',async()=>{
  await agent.post('/api/exercises/'+exercise.id+'/favorite').expect(200);await agent.post('/api/exercises/'+exercise.id+'/favorite').expect(200);
  const fav=await agent.get('/api/exercises?favorites=true').expect(200);assert.ok(fav.body.items.some(x=>x.id===exercise.id));
  const others=await other.get('/api/exercises?favorites=true').expect(200);assert.equal(others.body.items.length,0);
  await agent.delete('/api/exercises/'+exercise.id+'/favorite').expect(200);
 });
 const payload=()=>({title:'Проверка силы',performed_at:new Date().toLocaleDateString('en-CA',{timeZone:'Asia/Yekaterinburg'}),duration_min:45,exercises:[{exercise_id:exercise.id,sets:[{weight_kg:50,reps:10,rpe:8,is_warmup:false},{weight_kg:90,reps:10,rpe:5,is_warmup:true}]}]});
 await t.test('Тренировки: создание, владение и расчёт Эпли без разминки',async()=>{
  const res=await agent.post('/api/workouts').send(payload()).expect(201);workoutId=res.body.id;assert.equal(res.body.exercises[0].sets.length,2);
  await other.get('/api/workouts/'+workoutId).expect(404);await other.put('/api/workouts/'+workoutId).send(payload()).expect(404);await other.delete('/api/workouts/'+workoutId).expect(404);
  const records=await agent.get('/api/progress/records').expect(200);assert.equal(Number(records.body[0].best_weight),50);assert.equal(Number(records.body[0].best_1rm),66.67);
  const summary=await agent.get('/api/progress/summary').expect(200);assert.equal(Number(summary.body.month_volume),500);assert.equal(summary.body.total_workouts,1);assert.equal(summary.body.streak,1);
 });
 await t.test('Редактирование и удаление пересчитывают рекорды, копия независима',async()=>{
  const b=payload();b.exercises[0].sets[0].weight_kg=30;await agent.put('/api/workouts/'+workoutId).send(b).expect(200);
  const r=await agent.get('/api/progress/records').expect(200);assert.equal(Number(r.body[0].best_weight),30);
  const copy=await agent.post('/api/workouts/'+workoutId+'/duplicate').expect(201);assert.notEqual(copy.body.id,workoutId);
  await agent.delete('/api/workouts/'+workoutId).expect(200);await agent.delete('/api/workouts/'+copy.body.id).expect(200);
  const noRecords=await agent.get('/api/progress/records').expect(200);assert.equal(noRecords.body.length,0);
 });
 await t.test('Refresh вращается, старый refresh отклоняется',async()=>{
  const login=await agent.post('/api/auth/login').send({email,password:'Testpass123'}).expect(200);const old=login.headers['set-cookie'].find(x=>x.startsWith('refresh_token=')).split(';')[0];
  await agent.post('/api/auth/refresh').expect(200);await request(app).post('/api/auth/refresh').set('Cookie',old).expect(401);await agent.get('/api/auth/me').expect(200);
 });
 await t.test('Профиль: валидация, загрузка и пароль требуют CSRF',async()=>{
  await agent.put('/api/profile').send({username:'Обновлённое имя',body_weight:75,goal:'strength'}).expect(200);
  await agent.put('/api/profile').send({username:'X',body_weight:-5}).expect(422);
  await agent.post('/api/profile/avatar').attach('avatar',Buffer.from('<script>evil</script>'),{filename:'evil.png',contentType:'image/png'}).expect(422);
  const png=Buffer.from('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+a3ioAAAAASUVORK5CYII=','base64');
  const avatar=await agent.post('/api/profile/avatar').attach('avatar',png,{filename:'test.png',contentType:'image/png'}).expect(200);assert.match(avatar.body.avatar_url,/^\/uploads\/[a-f0-9-]+\.png$/);
  await agent.put('/api/profile/password').send({current_password:'Testpass123',new_password:'Newpass123'}).expect(403);
 });
 await t.test('Админ: серверная защита, CRUD, справочники и роли',async()=>{
  await agent.get('/api/admin/stats').expect(403);await request(app).get('/api/admin/stats').expect(401);await request(app).get('/admin/').expect(302);
  adminCsrf=tokenFrom(await admin.get('/api/health'));
  const a=await admin.post('/api/auth/login').send({email:'admin@happyfit.local',password:'admin12345'}).expect(200);
  const stats=await admin.get('/api/admin/stats').expect(200);assert.ok(stats.body.exercises>=28);
  const eq=(await admin.get('/api/meta/equipment')).body[0],m=(await admin.get('/api/meta/muscles')).body[0];
  const b={title:'Тестовое упражнение',slug:'test-'+suffix,description:'Описание тестового упражнения',technique:'Первый шаг.\nВторой шаг.',vk_video_url:'https://vk.com/video_ext.php?oid=-1&id=0000',difficulty:'beginner',duration_sec:60,is_published:false,muscles:[{id:m.id,is_primary:true}],equipment:[eq.id]};
  await admin.post('/api/admin/exercises').send(b).expect(403);
  const created=await admin.post('/api/admin/exercises').set('X-CSRF-Token',adminCsrf).send(b).expect(201);adminExerciseId=created.body.id;
  await agent.get('/api/exercises/'+b.slug).expect(404);b.is_published=true;
  await admin.put('/api/admin/exercises/'+adminExerciseId).set('X-CSRF-Token',adminCsrf).send(b).expect(200);await agent.get('/api/exercises/'+b.slug).expect(200);
  await admin.delete('/api/admin/muscles/'+m.id).set('X-CSRF-Token',adminCsrf).expect(409);
  const dictionary=await admin.post('/api/admin/equipment').set('X-CSRF-Token',adminCsrf).send({name:'Тестовый снаряд',slug:'test-'+suffix}).expect(201);
  await admin.put('/api/admin/equipment/'+dictionary.body.id).set('X-CSRF-Token',adminCsrf).send({name:'Новый снаряд',slug:'test-'+suffix}).expect(200);
  await admin.delete('/api/admin/equipment/'+dictionary.body.id).set('X-CSRF-Token',adminCsrf).expect(200);
  await admin.patch('/api/admin/users/'+a.body.id+'/role').set('X-CSRF-Token',adminCsrf).send({role:'user'}).expect(409);
  await admin.patch('/api/admin/users/'+otherId+'/role').set('X-CSRF-Token',adminCsrf).send({role:'admin'}).expect(200);await other.get('/api/admin/stats').expect(200);
  await admin.patch('/api/admin/users/'+otherId+'/role').set('X-CSRF-Token',adminCsrf).send({role:'user'}).expect(200);await other.get('/api/admin/stats').expect(403);
  await admin.delete('/api/admin/exercises/'+adminExerciseId).set('X-CSRF-Token',adminCsrf).expect(200);adminExerciseId=null;
 });
 await t.test('Смена пароля и logout отзывают access и refresh',async()=>{
  await agent.put('/api/profile/password').set('X-CSRF-Token',csrf).send({current_password:'Testpass123',new_password:'Newpass123'}).expect(200);await agent.get('/api/auth/me').expect(401);await agent.post('/api/auth/refresh').expect(401);
  await agent.post('/api/auth/login').send({email,password:'Newpass123'}).expect(200);const before=await agent.get('/api/auth/me').expect(200);assert.equal(before.body.id,userId);
  await agent.post('/api/auth/logout').expect(200);await agent.get('/api/auth/me').expect(401);
 });
 await t.test('Rate limiting и отклонение cross-origin запросов',async()=>{
  await request(app).post('/api/auth/logout').set('Origin','https://untrusted.example').expect(403);
  for(let i=0;i<5;i++)await request(app).post('/api/auth/login').send({email:`missing-${suffix}@happyfit.local`,password:'Invalid123'}).expect(401);
  const limited=await request(app).post('/api/auth/login').send({email:`missing-${suffix}@happyfit.local`,password:'Invalid123'}).expect(429);assert.ok(limited.headers['retry-after']);
 });
});

```

## 📄 C:\Users\Саня\Desktop\упглеб\tests\validation.test.js

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { validPassword,safeVideo,validateWorkout,validateExercise } from '../server/middleware/validator.js';
test('Пароли: буква, цифра, минимум и ограничение bcrypt в байтах',()=>{
 assert.equal(validPassword('abcd1234'),true);assert.equal(validPassword('12345678'),false);assert.equal(validPassword('abcdefgh'),false);assert.equal(validPassword('я'.repeat(36)+'1'),false);
});
test('VK URL: точный хост, HTTPS, embed и числовые идентификаторы',()=>{
 assert.equal(safeVideo('https://vk.com/video_ext.php?oid=-123&id=456&hd=2'),true);
 for(const value of ['javascript:alert(1)','https://vk.com.evil.com/video_ext.php?oid=1&id=1','http://vk.com/video_ext.php?oid=1&id=1','https://vk.com/video_ext.php?oid=1','https://vk.com/video1_1'])assert.equal(safeVideo(value),false);
});
test('Вложенная валидация тренировок: дата, подходы, вес, повторы и RPE',()=>{
 const workout={title:'Тестовая тренировка',performed_at:'2026-01-01',duration_min:45,exercises:[{exercise_id:1,sets:[{weight_kg:20,reps:10,rpe:8,is_warmup:false}]}]};
 assert.doesNotThrow(()=>validateWorkout(workout));
 for(const invalid of [{...workout,performed_at:'2026-02-31'},{...workout,performed_at:'2099-01-01'},{...workout,exercises:[]},{...workout,exercises:[{exercise_id:1,sets:[{weight_kg:-1,reps:0,rpe:11}]}]}])assert.throws(()=>validateWorkout(invalid),e=>e.status===422);
});

```

## 📄 C:\Users\Саня\Desktop\упглеб\README.md

```markdown
# HappyFit ☺

Локальный каталог спортивных упражнений с видео VK, дневником, аналитикой и административной панелью. Express + PostgreSQL (`pg`, чистый SQL), HTML + CSS + Vanilla JavaScript ES modules. Без ORM и UI-фреймворков.

## Быстрый старт

Требования: **Node.js ≥ 18**, **PostgreSQL ≥ 14**, npm. Служба PostgreSQL должна работать на `localhost:5432`.

```sh
npm install
npm run db:setup
npm start
```

Откройте **http://localhost:3000**. В текущем подготовленном окружении `.env` настроен на **3001**, потому что порт 3000 занят другим приложением: **http://localhost:3001**.

`db:setup` создаёт отдельную БД `happyfit`, применяет схему и запускает seed. При отсутствии `.env` создаётся файл с криптографически случайным `JWT_SECRET` и локальным подключением `postgres:postgres`. Если ваш пароль PostgreSQL другой, сначала настройте окружение:

**PowerShell**

```powershell
Copy-Item .env.example .env
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

Скопируйте выведенное значение в `JWT_SECRET` внутри `.env`, укажите собственный `DATABASE_URL` и запустите `npm run db:setup`. Сам секрет не публикуйте.

```dotenv
DATABASE_URL=postgresql://postgres:ВАШ_ПАРОЛЬ@localhost:5432/happyfit
JWT_SECRET=СЛУЧАЙНАЯ_СТРОКА_МИНИМУМ_32_СИМВОЛА
NODE_ENV=development
PORT=3000
HOST=127.0.0.1
```

Спецсимволы в пароле URL нужно percent-encode. При необходимости создайте БД вручную:

```sh
createdb -h localhost -U postgres happyfit
```

`db:setup` работает с выделенными БД `happyfit` или `happyfit_<суффикс>`; для автоматического создания нужен доступ к БД `postgres` и право `CREATEDB`. Уже существующая схема применяется без удаления данных.

## Аккаунты для демонстрации

| Роль | Email | Пароль |
| --- | --- | --- |
| Администратор | `admin@happyfit.local` | `admin12345` |
| Пользователь | `demo@happyfit.local` | `demo12345` |

Seed содержит 8 групп мышц, 8 типов оборудования, 28 упражнений с описаниями и пошаговой техникой, 12 тренировок демо-пользователя за последние 55 дней. Повторный seed не перезаписывает существующие записи и пароли. Если для демонстрационного аккаунта поменяли пароль, исходные данные в этой таблице уже не действуют.

## Команды

| Команда | Действие |
| --- | --- |
| `npm start` | Express, статические страницы и API |
| `npm run dev` | Запуск через nodemon с перезапуском сервера |
| `npm run db:setup` | Создание БД, схема и seed |
| `npm run db:seed` | Повторное наполнение без удаления существующих данных |
| `npm run db:reset -- --confirm` | Удаление таблиц HappyFit и повторное создание с seed |
| `npm run check` | Проверка синтаксиса всех JS-файлов |
| `npm test` | Проверки валидаторов и интеграционные сценарии на PostgreSQL |
| `node scripts/export-source.js` | Полный текст всех исходников в `SOURCES.md` |

`db:reset` без `--confirm` не удаляет таблицы. При занятом порте измените `PORT` в `.env`. В production `secure` cookies требуют HTTPS; для локального HTTP оставьте `NODE_ENV=development`.

## Что доступно

- `/` — редакционный лендинг, фотоколлаж, бегущая строка, bento, каталог и CTA.
- `/exercises.html` — поиск с debounce, мультифильтры, избранное, сортировка, страницы/подгрузка, URL-sync, skeleton и пустое состояние. Внутри одной группы фильтров действует OR; между группами — AND.
- `/exercise.html?slug=bench-press` (также `?id=`) — техника, VK-плеер, избранное, добавление в новую или существующую тренировку, рекорд, история и средний объём.
- `/diary.html` — месячная лента, создание, просмотр, изменение, дублирование и удаление; поиск упражнений, подходы, RPE, разминка, перестановка стрелками, моментальный тоннаж.
- `/progress.html` — метрики, 12 недель объёма, формула Эпли, динамика рабочих весов и тепловая карта за 90 дней. Все показатели берутся из SQL. Собственные SVG-графики с доступными фокусируемыми точками и подсказками.
- `/profile.html` — имя, цель, параметры тела, аватар с круговым превью и масштабированием, смена пароля и выход.
- `/admin/` — статистика и последние тренировки; `exercises.html` — полный CRUD и публикация; `users.html` — поиск, роли и удаление; `dictionaries.html` — CRUD мышц и оборудования. В таблицах доступна сортировка текущей страницы.
- `/404.html`, `/403.html`, `/500.html` — собственные страницы ошибок. Неизвестные HTML-пути возвращают HTTP 404, API — JSON.

## Архитектура

```text
server/
  index.js                  запуск, проверка конфигурации и БД, завершение
  app.js                    Express, CSP, CSRF cookie, статические файлы
  db/pool.js                pg Pool и транзакции
  db/schema.sql             DDL, FK, CHECK, индексы
  db/setup.js, seed.js       настройка и воспроизводимые демо-данные
  middleware/               JWT, роли, CSRF, rate limiting, валидация, ошибки
  controllers/auth.js       регистрация и жизненный цикл сессий
  services/                 SQL каталога, транзакции дневника и рекордов
  routes/                   auth, meta, exercises, workouts, progress, profile, admin
public/
  *.html, admin/*.html       отдельные страницы
  css/                      токены, reset, компоненты, сетки и стили страниц
  js/api.js                 fetch, single-flight refresh, ошибки
  js/ui.js                  безопасный DOM, модалки, тосты, таблицы, карточки
  js/workout-editor.js       редактор тренировки и добавление упражнения
  js/charts.js              собственные SVG-графики
  js/pages/                 отдельные модули страниц
  assets/                   SVG-иконки и резервное изображение
  uploads/                  локальные аватары со случайными именами
tests/                      unit и интеграционные сценарии
scripts/                    проверка синтаксиса, генерация HTML, экспорт исходников
```

`app.js` отделён от запуска, поэтому HTTP-сценарии тестируются без занятия порта. Владелец берётся из проверенного JWT и существующей сессии, а не из тела запроса. Запись тренировки, её состав и пересчёт рекордов выполняются в одной транзакции с блокировкой пользователя. Уменьшение веса или удаление тренировки корректно уменьшает/удаляет рекорд.

### Нормализация

Основные сущности соответствуют 3НФ: данные пользователей, упражнений и тренировок разделены; мышцы и оборудование — отдельные справочники; M2M реализованы через таблицы связей; подход принадлежит конкретному упражнению в тренировке. Нет массивов/JSON в хранимых основных сущностях и транзитивных зависимостей. JSON-агрегация используется только для формы API-ответов. `personal_records` — явно выделенный производный кэш, который пересчитывается из нормализованных подходов; он не является источником первичных данных.

Индексы покрывают FK, сложность и пользовательские даты тренировок. Каталог использует whitelisted условия и `EXISTS`; тоннаж — `SUM(weight_kg * reps)` с `DATE_TRUNC`; расчётный 1RM — `weight * (1 + reps / 30)`. Разминочные подходы не участвуют в тоннаже и рекордах. Для упражнений без внешнего отягощения указывайте 0 кг; 1RM не отражает фактическую нагрузку собственного веса.

## API

Префикс `/api`; ошибки имеют вид `{ "error": { "code", "message", "fields" } }`. `fields` присутствует при ошибках валидации. Максимальный `limit` — 50; некорректный лимит заменяется на 12.

| Раздел | Маршруты |
| --- | --- |
| auth | `POST register`, `POST login`, `POST refresh`, `POST logout`, `GET me` |
| meta | `GET muscles`, `GET equipment` |
| exercises | `GET /`, `GET /:slug`, `POST/DELETE /:id/favorite` |
| workouts | `GET/POST /`, `GET/PUT/DELETE /:id`, `POST /:id/duplicate` |
| progress | `GET summary`, `GET records`, `GET exercise/:id` |
| profile | `GET/PUT /`, `POST avatar`, `PUT password` |
| admin | `GET stats`, CRUD `exercises`, `muscles`, `equipment`; `GET users`, `PATCH users/:id/role`, `DELETE users/:id`, `GET workouts` |

Фильтры каталога: `q`, `muscles`/`muscles[]`, `equipment`/`equipment[]`, `difficulty`/`difficulty[]`, `sort=new|popular|alpha`, `page`, `limit`, `favorites=true`. CSV и повторяющиеся query-параметры поддерживаются. Популярность — число добавлений упражнения в тренировки.

## Безопасность

- [x] Все значения в SQL передаются параметрами; динамические имена таблиц и сортировки — только из константных whitelist.
- [x] bcryptjs cost 12; проверяется ограничение bcrypt в 72 **байта**.
- [x] JWT HS256: issuer, срок 15 минут, HttpOnly + SameSite=Strict; секрет не короче 32 символов.
- [x] Refresh — 48 случайных байт, 7 дней; в БД хранится только SHA-256. Токен вращается в транзакции без продления исходного срока.
- [x] Каждый access проверяется по существующей сессии. Выход отзывает сессию, смена пароля — все сессии пользователя. Роль читается из БД, поэтому отзыв прав действует сразу.
- [x] Доступ к тренировкам ограничен владельцем в SQL; профиль и прогресс используют только текущего пользователя.
- [x] Админ защищён на API и HTML-маршрутах. Нельзя удалить себя или поменять себе роль.
- [x] Double-submit `X-CSRF-Token` на пароль и все изменения админки. Дополнительно проверяются Origin и Sec-Fetch-Site. CORS не включён.
- [x] CSP без unsafe-inline, nosniff, frame-ancestors, Referrer-Policy. VK-плееры разрешены только с точных HTTPS-хостов.
- [x] Пользовательский текст вставляется через `textContent`/DOM-узлы. Ни одного `innerHTML` в клиентском коде.
- [x] Собственный rate limiter: логин 5 / 15 минут на IP+email, регистрация 3 / час на IP, глобально API 100 / 15 минут на IP.
- [x] Аватары: ≤ 2 МБ, проверка MIME и magic bytes, JPEG/PNG/WebP, случайные имена, запрет SVG. Старый аватар удаляется после сохранения нового.
- [x] Лимит JSON 200 КБ, ручная серверная валидация, FK/CHECK на уровне БД. Ошибки сервера не раскрывают stack клиенту.

## Проверка приёмки

`npm run check` проверяет синтаксис; `npm test` запускает интеграционные проверки **на настоящем PostgreSQL**. Нужны готовая схема и исходный seed-администратор. Тесты создают отдельные аккаунты с уникальными email и удаляют только собственные данные; не используйте демонстрационную установку с изменённым паролем админа для этих тестов.

| Пункты запроса | Как проверить |
| --- | --- |
| 1–2. Аутентификация, роли, хеши | Регистрация/вход/выход; тесты refresh, bcrypt, sessions; SQL `SELECT token_hash FROM sessions` |
| 3. Каталог | Выберите грудь + штангу, сортировку, поиск; скопируйте URL; проверьте избранное и подгрузку |
| 4. Упражнение | Откройте жим лёжа, отметьте сердечко, добавьте в новую/существующую тренировку; реальное видео добавляется администратором |
| 5. Дневник | Создайте тренировку, добавьте 2 упражнения, переставьте стрелками, добавьте разминку и рабочие подходы, измените/дублируйте/удалите |
| 6. Прогресс | Войдите как demo; измените рабочий вес и проверьте график, тоннаж и рекорд |
| 7. Профиль | Измените имя/цель, загрузите и масштабируйте фото, смените пароль; после смены требуется новый вход |
| 8. Админка | Войдите как admin; создайте упражнение, снимите публикацию, измените словарь; проверьте защиту используемых записей |
| 9. Ошибки | Неизвестный URL, `/403.html`, `/500.html`; API неизвестного пути возвращает JSON 404 |
| 10–11. Доступ и безопасность | Интеграционные сценарии чужого владельца, ролей, SQL-строки, CSRF, Origin, rate limiter и загрузок |
| 12–13. Адаптивность и доступность | 360 / 768 / 1024 / 1440 px, Tab, Escape, reduced motion; desktop sidebar и мобильный drawer/bottom-nav |
| 14–15. Seed и старт | `npm install && npm run db:setup && npm start` в настроенном окружении |

Клиент использует нативные `<dialog>`: удержание фокуса, Escape, backdrop, восстановление фокуса и блокировка прокрутки. Ошибки полей отмечены `aria-invalid`, тосты объявляются через ARIA-live. Для списков есть skeleton, для отсутствующих данных — пустые состояния. Удаление тренировки и избранное обновляются оптимистично с откатом при ошибке. Перестановка упражнений выполнена доступными кнопками вверх/вниз.

## Известные ограничения

1. **VK seed использует разрешённые заданием placeholder URL** (`oid=-1&id=0000`), а не настоящие ролики. Вместо нерабочего iframe показано превью и пояснение; замените URL в админке. Для настоящего URL плеер загружается по нажатию Play, ссылка на VK остаётся доступной при блокировке iframe. Приложение не может прочитать состояние чужого iframe из-за same-origin policy.
2. Google Fonts и изображения Unsplash требуют интернета; системные шрифты подхватываются автоматически. Фотографии служат общими иллюстрациями, а не точным кадром каждого упражнения. Функциональность и данные работают локально без этих сервисов.
3. Rate limiter хранит счётчики в памяти одного процесса. Общий лимит 100 API-запросов / 15 минут задан в ТЗ и может быть заметен при очень активной демонстрации; он сбрасывается после перезапуска.
4. Восстановление пароля и смена email через почту не входят в локальный MVP; ссылка восстановления скрыта. Пароль меняется из профиля.
5. Аватар обрезается по центру с масштабированием. Перетаскивание области обрезки не реализовано.
6. Статический HTML админки защищён до выдачи: при истёкшем access cookie переход туда возвращает на вход. На уже открытых страницах API автоматически обновляет access через refresh.
7. Даты тренировок и «сегодня» на клиенте/валидаторе используют Asia/Yekaterinburg; PostgreSQL использует свой `CURRENT_DATE`. Для согласованного перехода суток настройте тот же часовой пояс БД (`ALTER DATABASE happyfit SET timezone TO 'Asia/Yekaterinburg'`).

Полный исходный код по файлам доступен также в `SOURCES.md`. Секреты `.env`, загруженные аватары и `node_modules` в экспорт не включаются.

```

