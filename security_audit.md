import { Injectable, UnauthorizedException, BadRequestException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import * as crypto from 'crypto';
import { UsersService } from '../users/users.service';

@Injectable()
export class AuthService {
  private readonly DUMMY_HASH = '$2b$12$e85.q9a4R.J5w.x1A4y3U.k5T8G9J0A1B2C3D4E5F6G7H8I9J0K';

  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  private sanitizeInput(input: string): string {
    if (!input || typeof input !== 'string') return '';
    return input.trim();
  }

  private sanitizeEmail(email: string): string {
    if (!email || typeof email !== 'string') return '';
    return email.trim().toLowerCase();
  }

  private sanitizeUser<T extends Record<string, any>>(user: T): Omit<T, 'password' | 'resetPasswordToken' | 'resetPasswordExpires' | 'refreshToken'> {
    if (!user) return null as any;
    const { password, resetPasswordToken, resetPasswordExpires, refreshToken, ...sanitizedUser } = user;
    return sanitizedUser;
  }

  async validateUser(email: string, pass: string): Promise<any> {
    const cleanEmail = this.sanitizeEmail(email);
    const cleanPass = this.sanitizeInput(pass);

    if (!cleanEmail || !cleanPass) {
      throw new BadRequestException('Invalid credentials');
    }

    const user = await this.usersService.findByEmail(cleanEmail);

    const hashToCompare = user && user.password ? user.password : this.DUMMY_HASH;
    const isMatch = await bcrypt.compare(cleanPass, hashToCompare);

    if (!user || !isMatch) {
      throw new UnauthorizedException('Invalid email or password');
    }

    return this.sanitizeUser(user);
  }

  async login(user: any) {
    if (!user || !user.id) {
      throw new UnauthorizedException('Invalid credentials');
    }

    const sanitized = this.sanitizeUser(user);
    const payload = {
      sub: sanitized.id,
      email: sanitized.email,
      role: sanitized.role,
    };

    return {
      access_token: this.jwtService.sign(payload),
      user: sanitized,
    };
  }

  async register(registerDto: any): Promise<any> {
    const cleanEmail = this.sanitizeEmail(registerDto.email);
    const cleanPassword = this.sanitizeInput(registerDto.password);

    if (!cleanEmail || !cleanPassword) {
      throw new BadRequestException('Email and password are required');
    }

    const existingUser = await this.usersService.findByEmail(cleanEmail);
    if (existingUser) {
      throw new BadRequestException('User already exists');
    }

    const saltRounds = 12;
    const hashedPassword = await bcrypt.hash(cleanPassword, saltRounds);

    const newUser = await this.usersService.create({
      ...registerDto,
      email: cleanEmail,
      password: hashedPassword,
    });

    return this.sanitizeUser(newUser);
  }

  async generatePasswordResetToken(email: string): Promise<string> {
    const cleanEmail = this.sanitizeEmail(email);
    const user = await this.usersService.findByEmail(cleanEmail);

    if (!user) {
      return 'If that email exists in our system, a password reset link has been sent.';
    }

    const rawToken = crypto.randomBytes(32).toString('hex');
    const hashedToken = crypto.createHash('sha256').update(rawToken).digest('hex');
    const expiresAt = new Date(Date.now() + 15 * 60 * 1000);

    await this.usersService.updateResetToken(user.id, hashedToken, expiresAt);

    return rawToken;
  }

  async resetPassword(token: string, newPassword: string): Promise<void> {
    const cleanToken = this.sanitizeInput(token);
    const cleanPassword = this.sanitizeInput(newPassword);

    if (!cleanToken || !cleanPassword) {
      throw new BadRequestException('Token and new password are required');
    }

    const hashedToken = crypto.createHash('sha256').update(cleanToken).digest('hex');
    const user = await this.usersService.findByResetToken(hashedToken);

    if (!user || !user.resetPasswordExpires || new Date(user.resetPasswordExpires) < new Date()) {
      throw new BadRequestException('Invalid or expired password reset token');
    }

    const saltRounds = 12;
    const hashedPassword = await bcrypt.hash(cleanPassword, saltRounds);

    await this.usersService.updatePassword(user.id, hashedPassword);
    await this.usersService.clearResetToken(user.id);
  }
}