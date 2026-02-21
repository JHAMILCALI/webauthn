# Implementación de WebAuthn (Passkeys) en React + Vite + TypeScript + NestJS

## 📋 Descripción General

Esta guía detalla cómo implementar autenticación sin contraseña usando passkeys/WebAuthn en un proyecto React + Vite con TypeScript para el frontend y NestJS para el backend, utilizando la librería `@passwordless-id/webauthn`.

**Características:**
- ✅ Autenticación biométrica (huella dactilar, Face ID, Windows Hello)
- ✅ Sin contraseñas - mayor seguridad
- ✅ Experiencia de usuario mejorada
- ✅ Compatible con todos los navegadores modernos
- ✅ Frontend: React + Vite + TypeScript
- ✅ Backend: NestJS + TypeScript

---

## 📁 Estructura de Archivos Recomendada

### Frontend (React + Vite)
```
frontend/
├── src/
│   ├── components/
│   │   └── auth/
│   │       ├── RegisterForm.tsx
│   │       ├── LoginForm.tsx
│   │       └── PasskeyButton.tsx
│   ├── services/
│   │   └── webauthn.service.ts
│   ├── hooks/
│   │   └── useWebAuthn.ts
│   ├── types/
│   │   └── auth.types.ts
│   └── App.tsx
```

### Backend (NestJS)
```
backend/
├── src/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.module.ts
│   │   └── dto/
│   │       ├── register.dto.ts
│   │       └── login.dto.ts
│   ├── users/
│   │   ├── users.service.ts
│   │   ├── users.module.ts
│   │   └── entities/
│   │       ├── user.entity.ts
│   │       └── credential.entity.ts
│   └── main.ts
```

---

# 🎨 PARTE 1: FRONTEND (React + Vite + TypeScript)

## 🚀 Instalación Frontend

```bash
npm install @passwordless-id/webauthn
```

---

## 🎯 Pasos de Implementación Frontend

### PASO 1: Tipos TypeScript

**Archivo: `src/types/auth.types.ts`**

```typescript
export interface User {
  id: string;
  username: string;
  email?: string;
  credentials?: Credential[];
}

export interface Credential {
  credentialId: string;
  publicKey: string;
  algorithm: string;
  counter: number;
  createdAt: Date;
}

export interface AuthResponse {
  success: boolean;
  user?: User;
  token?: string;
  message?: string;
}

export interface Challenge {
  challenge: string;
  expiresAt: number;
}
```

---

### PASO 2: Servicio de WebAuthn

**Archivo: `src/services/webauthn.service.ts`**

```typescript
import { client } from '@passwordless-id/webauthn';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

class WebAuthnService {
  /**
   * Obtiene un challenge del servidor
   */
  async getChallenge(): Promise<string> {
    const response = await fetch(`${API_URL}/api/auth/challenge`, {
      credentials: 'include'
    });
    
    if (!response.ok) {
      throw new Error('Error al obtener challenge');
    }
    
    const data = await response.json();
    return data.challenge;
  }

  /**
   * Registra un nuevo passkey para el usuario
   */
  async register(username: string, email?: string) {
    try {
      // 1. Obtener challenge del servidor
      const challenge = await this.getChallenge();

      // 2. Crear credencial en el dispositivo
      const registration = await client.register({
        challenge,
        user: username,
        userVerification: 'preferred',
        discoverable: 'preferred',
        timeout: 60000
      });

      // 3. Enviar al servidor para verificación
      const response = await fetch(`${API_URL}/api/auth/register`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        credentials: 'include',
        body: JSON.stringify({
          username,
          email,
          registration,
          challenge
        })
      });

      if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message || 'Error en el registro');
      }

      return await response.json();
    } catch (error: any) {
      console.error('Error en registro:', error);
      throw new Error(error.message || 'Error al registrar passkey');
    }
  }

  /**
   * Autentica al usuario con su passkey
   */
  async login(credentialIds?: string[]) {
    try {
      // 1. Obtener challenge del servidor
      const challenge = await this.getChallenge();

      // 2. Autenticar con el dispositivo
      const authentication = await client.authenticate({
        challenge,
        userVerification: 'preferred',
        timeout: 60000,
        ...(credentialIds && {
          allowCredentials: credentialIds.map(id => ({
            id,
            transports: ['internal', 'hybrid', 'usb', 'nfc', 'ble']
          }))
        })
      });

      // 3. Verificar en el servidor
      const response = await fetch(`${API_URL}/api/auth/login`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        credentials: 'include',
        body: JSON.stringify({
          authentication,
          challenge
        })
      });

      if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message || 'Error en el login');
      }

      return await response.json();
    } catch (error: any) {
      console.error('Error en login:', error);
      throw new Error(error.message || 'Error al autenticar');
    }
  }

  /**
   * Verifica si el navegador soporta WebAuthn
   */
  isAvailable(): boolean {
    return client.isAvailable();
  }

  /**
   * Verifica si el dispositivo soporta autenticadores locales
   */
  async isLocalAuthenticatorAvailable(): boolean {
    return await client.isLocalAuthenticator();
  }
}

export const webauthnService = new WebAuthnService();
```

---

### PASO 3: Hook personalizado de React

**Archivo: `src/hooks/useWebAuthn.ts`**

```typescript
import { useState } from 'react';
import { webauthnService } from '../services/webauthn.service';
import type { User, AuthResponse } from '../types/auth.types';

export function useWebAuthn() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [user, setUser] = useState<User | null>(null);

  const register = async (username: string, email?: string) => {
    setLoading(true);
    setError(null);

    try {
      const response: AuthResponse = await webauthnService.register(username, email);
      
      if (response.success && response.user) {
        setUser(response.user);
        return response;
      } else {
        throw new Error(response.message || 'Error en el registro');
      }
    } catch (err: any) {
      const errorMessage = err.message || 'Error al registrar';
      setError(errorMessage);
      throw err;
    } finally {
      setLoading(false);
    }
  };

  const login = async (credentialIds?: string[]) => {
    setLoading(true);
    setError(null);

    try {
      const response: AuthResponse = await webauthnService.login(credentialIds);
      
      if (response.success && response.user) {
        setUser(response.user);
        localStorage.setItem('authToken', response.token || '');
        return response;
      } else {
        throw new Error(response.message || 'Error en el login');
      }
    } catch (err: any) {
      const errorMessage = err.message || 'Error al autenticar';
      setError(errorMessage);
      throw err;
    } finally {
      setLoading(false);
    }
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem('authToken');
  };

  const checkSupport = () => {
    return webauthnService.isAvailable();
  };

  return {
    user,
    loading,
    error,
    register,
    login,
    logout,
    checkSupport
  };
}
```

---

### PASO 4: Componente de Registro

**Archivo: `src/components/auth/RegisterForm.tsx`**

```typescript
import { useState } from 'react';
import { useWebAuthn } from '../../hooks/useWebAuthn';

export function RegisterForm() {
  const [username, setUsername] = useState('');
  const [email, setEmail] = useState('');
  const { register, loading, error, checkSupport } = useWebAuthn();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    if (!checkSupport()) {
      alert('Tu navegador no soporta passkeys/WebAuthn');
      return;
    }

    try {
      await register(username, email);
      alert('¡Registro exitoso! Tu passkey ha sido creado.');
      // Redirigir o actualizar UI
    } catch (err) {
      console.error('Error:', err);
    }
  };

  return (
    <div className="register-form">
      <h2>Crear Cuenta con Passkey</h2>
      <p>Registra tu huella dactilar o Face ID para acceder sin contraseña</p>

      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="username">Usuario *</label>
          <input
            id="username"
            type="text"
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            placeholder="tu_usuario"
            required
            autoComplete="username"
          />
        </div>

        <div>
          <label htmlFor="email">Email (opcional)</label>
          <input
            id="email"
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            placeholder="tu@email.com"
            autoComplete="email"
          />
        </div>

        {error && (
          <div className="error-message" style={{ color: 'red' }}>
            {error}
          </div>
        )}

        <button type="submit" disabled={loading || !username}>
          {loading ? 'Registrando...' : '🔐 Registrar con Passkey'}
        </button>
      </form>

      <p className="info">
        Al hacer clic, se te pedirá usar tu huella dactilar, Face ID o PIN.
      </p>
    </div>
  );
}
```

---

### PASO 5: Componente de Login

**Archivo: `src/components/auth/LoginForm.tsx`**

```typescript
import { useWebAuthn } from '../../hooks/useWebAuthn';
import { useNavigate } from 'react-router-dom';

export function LoginForm() {
  const { login, loading, error, checkSupport } = useWebAuthn();
  const navigate = useNavigate();

  const handleLogin = async () => {
    if (!checkSupport()) {
      alert('Tu navegador no soporta passkeys/WebAuthn');
      return;
    }

    try {
      const response = await login();
      console.log('Login exitoso:', response);
      
      // Redirigir al dashboard o página principal
      navigate('/dashboard');
    } catch (err) {
      console.error('Error en login:', err);
    }
  };

  return (
    <div className="login-form">
      <h2>Iniciar Sesión</h2>
      <p>Usa tu huella dactilar o Face ID para acceder</p>

      {error && (
        <div className="error-message" style={{ color: 'red', marginBottom: '1rem' }}>
          {error}
        </div>
      )}

      <button 
        onClick={handleLogin} 
        disabled={loading}
        className="passkey-button"
        style={{
          padding: '1rem 2rem',
          fontSize: '1.1rem',
          cursor: loading ? 'wait' : 'pointer',
          backgroundColor: '#007bff',
          color: 'white',
          border: 'none',
          borderRadius: '8px'
        }}
      >
        {loading ? '🔄 Autenticando...' : '🔐 Login con Passkey'}
      </button>

      <p className="help-text" style={{ marginTop: '1rem', fontSize: '0.9rem' }}>
        Se te pedirá usar tu método de autenticación biométrica.
      </p>

      <div className="register-link" style={{ marginTop: '2rem' }}>
        <p>¿No tienes cuenta? <a href="/register">Regístrate aquí</a></p>
      </div>
    </div>
  );
}
```

---

# 🔧 PARTE 2: BACKEND (NestJS + TypeScript)

## 🚀 Instalación Backend

### 1. Crear proyecto NestJS (si no existe)
```bash
npm i -g @nestjs/cli
nest new backend
cd backend
```

### 2. Instalar dependencias necesarias
```bash
npm install @passwordless-id/webauthn
npm install @nestjs/config @nestjs/jwt @nestjs/passport passport passport-jwt
npm install class-validator class-transformer
npm install --save-dev @types/passport-jwt
```

---

## 🎯 Pasos de Implementación Backend

### PASO 1: Entidades TypeORM/Mongoose

**Archivo: `src/users/entities/credential.entity.ts`**

```typescript
export class Credential {
  credentialId: string;
  publicKey: string;
  algorithm: string;
  counter: number;
  transports?: string[];
  createdAt: Date;
}
```

**Archivo: `src/users/entities/user.entity.ts`**

```typescript
import { Credential } from './credential.entity';

export class User {
  id: string;
  username: string;
  email?: string;
  credentials: Credential[];
  createdAt: Date;
  lastLogin?: Date;
}
```

---

### PASO 2: DTOs de Validación

**Archivo: `src/auth/dto/register.dto.ts`**

```typescript
import { IsString, IsEmail, IsOptional, IsObject, IsNotEmpty } from 'class-validator';

export class RegisterDto {
  @IsString()
  @IsNotEmpty()
  username: string;

  @IsEmail()
  @IsOptional()
  email?: string;

  @IsObject()
  @IsNotEmpty()
  registration: any;

  @IsString()
  @IsNotEmpty()
  challenge: string;
}
```

**Archivo: `src/auth/dto/login.dto.ts`**

```typescript
import { IsObject, IsString, IsNotEmpty } from 'class-validator';

export class LoginDto {
  @IsObject()
  @IsNotEmpty()
  authentication: any;

  @IsString()
  @IsNotEmpty()
  challenge: string;
}
```

---

### PASO 3: Servicio de Usuarios

**Archivo: `src/users/users.service.ts`**

```typescript
import { Injectable, ConflictException, NotFoundException } from '@nestjs/common';
import { User } from './entities/user.entity';
import { Credential } from './entities/credential.entity';

@Injectable()
export class UsersService {
  // Simulación de base de datos (reemplazar con TypeORM/Mongoose)
  private users: Map<string, User> = new Map();

  async createUser(userData: {
    username: string;
    email?: string;
    credential: Credential;
  }): Promise<User> {
    // Verificar si el usuario ya existe
    const existingUser = Array.from(this.users.values()).find(
      (u) => u.username === userData.username,
    );

    if (existingUser) {
      throw new ConflictException('El usuario ya existe');
    }

    // Crear nuevo usuario
    const userId = this.generateId();
    const newUser: User = {
      id: userId,
      username: userData.username,
      email: userData.email,
      credentials: [userData.credential],
      createdAt: new Date(),
    };

    this.users.set(userId, newUser);
    return newUser;
  }

  async findByCredentialId(credentialId: string): Promise<{ user: User; credential: Credential } | null> {
    for (const user of this.users.values()) {
      const credential = user.credentials.find(
        (c) => c.credentialId === credentialId,
      );
      if (credential) {
        return { user, credential };
      }
    }
    return null;
  }

  async updateCredentialCounter(
    userId: string,
    credentialId: string,
    counter: number,
  ): Promise<void> {
    const user = this.users.get(userId);
    if (!user) {
      throw new NotFoundException('Usuario no encontrado');
    }

    const credential = user.credentials.find(
      (c) => c.credentialId === credentialId,
    );
    if (credential) {
      credential.counter = counter;
    }
  }

  async updateLastLogin(userId: string): Promise<void> {
    const user = this.users.get(userId);
    if (user) {
      user.lastLogin = new Date();
    }
  }

  private generateId(): string {
    return `user_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

---

### PASO 4: Módulo de Usuarios

**Archivo: `src/users/users.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

---

### PASO 5: Servicio de Autenticación WebAuthn

**Archivo: `src/auth/auth.service.ts`**

```typescript
import { Injectable, UnauthorizedException, BadRequestException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { server } from '@passwordless-id/webauthn';
import { UsersService } from '../users/users.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';
import { Credential } from '../users/entities/credential.entity';

@Injectable()
export class AuthService {
  // Almacenamiento temporal de challenges (usar Redis en producción)
  private challenges: Map<string, { challenge: string; expiresAt: number }> = new Map();

  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {
    // Limpiar challenges expirados cada 5 minutos
    setInterval(() => this.cleanExpiredChallenges(), 5 * 60 * 1000);
  }

  /**
   * Genera un challenge aleatorio
   */
  generateChallenge(): { challenge: string; sessionId: string } {
    const challenge = server.randomChallenge();
    const sessionId = this.generateSessionId();

    // Guardar con expiración de 5 minutos
    this.challenges.set(sessionId, {
      challenge,
      expiresAt: Date.now() + 5 * 60 * 1000,
    });

    return { challenge, sessionId };
  }

  /**
   * Verifica un challenge
   */
  private verifyChallenge(challenge: string): boolean {
    for (const [sessionId, data] of this.challenges.entries()) {
      if (data.challenge === challenge) {
        if (Date.now() > data.expiresAt) {
          this.challenges.delete(sessionId);
          return false;
        }
        this.challenges.delete(sessionId);
        return true;
      }
    }
    return false;
  }

  /**
   * Registra un nuevo usuario con passkey
   */
  async register(registerDto: RegisterDto, origin: string) {
    const { username, email, registration, challenge } = registerDto;

    // Verificar challenge
    if (!this.verifyChallenge(challenge)) {
      throw new BadRequestException('Challenge inválido o expirado');
    }

    try {
      // Verificar el registro con WebAuthn
      const verified = await server.verifyRegistration(registration, {
        challenge,
        origin,
      });

      // Crear credencial
      const credential: Credential = {
        credentialId: verified.credential.id,
        publicKey: verified.credential.publicKey,
        algorithm: verified.credential.algorithm,
        counter: 0,
        transports: registration.transports,
        createdAt: new Date(),
      };

      // Crear usuario
      const user = await this.usersService.createUser({
        username,
        email,
        credential,
      });

      // Generar JWT
      const token = this.generateJwt(user.id, user.username);

      return {
        success: true,
        user: {
          id: user.id,
          username: user.username,
          email: user.email,
        },
        token,
        message: 'Usuario registrado exitosamente',
      };
    } catch (error) {
      throw new BadRequestException(error.message || 'Error al registrar usuario');
---

## 🔧 Configuración de Variables de Entorno

### Frontend
**Archivo: `frontend/.env`**

```env
VITE_API_URL=http://localhost:3000
```

### Backend (NestJS)
**Archivo: `backend/.env`**

```env
PORT=3000
JWT_SECRET=tu-secret-key-super-seguro-cambiar-en-produccionow new BadRequestException('Challenge inválido o expirado');
    }
 el Proyecto Completo

### 1. Iniciar el Backend (NestJS)
```bash
cd backend
npm install
npm run start:dev
```
El backend estará en: **http://localhost:3000**

### 2. Iniciar el Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```
El frontend estará en: **http://localhost:5173**

### 3. Abrir en el navegador
```
http://localhost:5173
```

**IMPORTANTE:** Usa `localhost`, NO `127.0.0.1` para evitar errores de dominio con WebAuthn
      );

      // Actualizar contador y último login
      await this.usersService.updateCredentialCounter(
        user.id,
        credentialId,
        verified.counter,
      );
      await this.usersService.updateLastLogin(user.id);

      // Generar JWT
      const token = this.generateJwt(user.id, user.username);

      return {
        success: true,
        user: {
          id: user.id,
          username: user.username,
          email: user.email,
        },
        token,
        message: 'Login exitoso',
      };
    } catch (error) {
      throw new UnauthorizedException(error.message || 'Error al autenticar');
    }
  }

  /**
   * Genera un JWT token
   */
  private generateJwt(userId: string, username: string): string {
    const payload = { sub: userId, username };
    return this.jwtService.sign(payload);
  }

  /**
   * Genera un ID de sesión único
   */
  private generateSessionId(): string {
    return `session_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  /**
   * Limpia challenges expirados
   */
  private cleanExpiredChallenges(): void {
    const now = Date.now();
    for (const [sessionId, data] of this.challenges.entries()) {
      if (now > data.expiresAt) {
### Frontend (React + Vite)
- [ ] Instalar dependencias: `npm install @passwordless-id/webauthn`
- [ ] Crear tipos TypeScript (auth.types.ts)
- [ ] Implementar servicio WebAuthn (webauthn.service.ts)
- [ ] Crear hook useWebAuthn
- [ ] Crear componente RegisterForm
- [ ] Crear componente LoginForm
- [ ] Configurar variables de entorno (.env)
- [ ] Probar registro desde el navegador
- [ ] Probar login desde el navegador

### Backend (NestJS)
- [ ] Crear proyecto NestJS o usar existente
- [ ] Instalar dependencias: `@passwordless-id/webauthn`, `@nestjs/jwt`, etc.
- [ ] Crear entidades (User, Credential)
- [ ] Crear DTOs de validación (RegisterDto, LoginDto)
- [ ] Implementar UsersService
- [ ] Implementar AuthService con WebAuthn
- [ ] Crear AuthController
- [ ] Configurar AuthModule con JWT
- [ ] Configurar CORS en main.ts
- [ ] Configurar variables de entorno (.env)
- [ ] Probar endpoints con Postman/Insomnia

### General
- [ ] Verificar comunicación frontend-backend
- [ ] Probar flujo completo: registro → login
- [ ] Implementar manejo de errores
- [ ] Probar en Chrome, Firefox, Edge
- [ ] Implementar base de datos real (TypeORM/Mongoose)
- [ ] Implementar Redis para challenges en producción
- [ ] Configurar HTTPS para producción
- [ ] Deploy y pruebas finales
import { Controller, Post, Get, Body, Req } from '@nestjs/common';
import { Request } from 'express';
import { AuthService } from './auth.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  /**
   * GET /auth/challenge
   * Genera un challenge para WebAuthn
   */
  @Get('challenge')
  getChallenge() {
    return this.authService.generateChallenge();
  }

  /**
   * POST /auth/register
   * Registra un nuevo usuario con passkey
   */
  @Post('register')
  async register(@Body() registerDto: RegisterDto, @Req() req: Request) {
    const origin = req.headers.origin || 'http://localhost:5173';
    return this.authService.register(registerDto, origin);
  }

  /**
   * POST /auth/login
   * Autentica al usuario con passkey
   */
  @Post('login')
  async login(@Body() loginDto: LoginDto, @Req() req: Request) {
    const origin = req.headers.origin || 'http://localhost:5173';
    return this.authService.login(loginDto, origin);
  }
}
```

---

### PASO 7: Módulo de Autenticación

**Archivo: `src/auth/auth.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { UsersModule } from '../users/users.module';

@Module({
  imports: [
    UsersModule,
    JwtModule.registerAsync({
      imports: [ConfigModule],
      useFactory: async (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET') || 'your-secret-key-change-in-production',
        signOptions: {
          expiresIn: '7d',
        },
      }),
      inject: [ConfigService],
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService],
  exports: [AuthService],
})
export class AuthModule {}
```

---

### PASO 8: Configuración Principal de NestJS

**Archivo: `src/main.ts`**

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Habilitar CORS
  app.enableCors({
    origin: ['http://localhost:5173', 'http://localhost:3000'],
    credentials: true,
  });

  // Validación global
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  // Prefijo global para todas las rutas
  app.setGlobalPrefix('api');

  const port = process.env.PORT || 3000;
  await app.listen(port);
  
  console.log(`🚀 Backend NestJS corriendo en http://localhost:${port}`);
}
bootstrap();
```

---

### PASO 9: Módulo Principal de la App

**Archivo: `src/app.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AuthModule } from './auth/auth.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
    AuthModule,
    UsersModule,
  ],
})
export class AppModule {}
```

---

### PASO 10: Controlador de App (Health Check)

**Archivo: `src/app.controller.ts`**

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller()
export class AppController {
  @Get('health')
  healthCheck() {
    return {
      status: 'OK',
      timestamp: new Date().toISOString(),
    };
  }
}

---

## 🔧 Configuración de Variables de Entorno

**Archivo: `.env` (Frontend)**

```env
VITE_API_URL=http://localhost:3000
```

**Archivo: `.env` (Backend)**

```env
PORT=3000
FRONTEND_URL=http://localhost:5173
NODE_ENV=development
```

---

## ▶️ Cómo Ejecutar

### 1. Backend
```bash
cd backend
npm install
npm run dev
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

### 3. Abrir en el navegador
```
http://localhost:5173
```

**IMPORTANTE:** Usa `localhost`, NO `127.0.0.1` para evitar errores de dominio.

---

## 🔒 Seguridad y Mejores Prácticas

1. **HTTPS en producción:** WebAuthn requiere HTTPS excepto para localhost
2. **Validar el origin:** Siempre verificar que el origin coincida con tu dominio
3. **Guardar counter:** Actualizar y validar el counter para prevenir replay attacks
4. **Timeout adecuado:** 60000ms (60 segundos) es un buen valor
5. **User verification:** Usar 'preferred' para mejor UX
6. **Credenciales descubribles:** 'preferred' permite autocompletado de passkeys
7. **Expiración de challenges:** Los challenges deben expirar en 5 minutos
8. **Base de datos real:** Reemplazar Map() con MongoDB, PostgreSQL, etc.
9. **JWT real:** Implementar autenticación con JWT o sesiones
10. **Rate limiting:** Prevenir ataques de fuerza bruta

---

## 🐛 Solución de Problemas Comunes

### Error: "NotAllowedError"
- **Causa:** Usuario canceló o timeout
- **Solución:** Aumentar timeout, verificar que el usuario complete la acción

### Error: "SecurityError: Invalid domain"
- **Causa:** Usar 127.0.0.1 en lugar de localhost
- **Solución:** Acceder siempre vía http://localhost:5173

### Error: "Challenge mismatch"
- **Causa:** Challenge expirado o diferente
- **Solución:** Generar nuevo challenge antes de cada operación

### Error: "Credential already exists"
- **Causa:** Intentar registrar el mismo passkey dos veces
- **Solución:** Usar discoverable: 'preferred' y manejar la excepción

### No funciona en navegador
- **Solución:** Verificar compatibilidad con https://caniuse.com/webauthn

---

## 📚 Referencias

- [Documentación oficial WebAuthn](https://webauthn.passwordless.id)
- [Playground de pruebas](http://localhost:8000/demos/playground.html)
- [Repositorio de la librería](https://github.com/passwordless-id/webauthn)
- [Especificación W3C WebAuthn](https://w3c.github.io/webauthn/)

---

## ✅ Checklist de Implementación

- [ ] Instalar dependencias frontend y backend
- [ ] Crear tipos TypeScript
- [ ] Implementar servicio WebAuthn
- [ ] Crear hook useWebAuthn
- [ ] Crear componente RegisterForm
- [ ] Crear componente LoginForm
- [ ] Implementar backend (modelo, servicio, controlador, rutas)
- [ ] Configurar variables de entorno
- [ ] Probar registro de usuario
- [ ] Probar login de usuario
- [ ] Implementar manejo de errores
- [ ] Añadir validaciones
- [ ] Probar en diferentes navegadores
- [ ] Preparar para producción (HTTPS, DB real, JWT)

---

**¡Listo!** Con esta guía puedes implementar un sistema completo de autenticación con passkeys en tu proyecto React + Vite.
