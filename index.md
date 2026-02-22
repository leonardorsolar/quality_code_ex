// Código com baixa qualidade

function calc(a: any, b: any, t: any) {
  if (t == 1) {
    return a + b
  } else if (t == 2) {
    return a - b
  } else {
    return null
  }
}


// Legíbilidade


class U {

  c(d: Date) {

    return new Date().getFullYear() - d.getFullYear();

  }

}


//Mal documentado (não explica propósito)

class Service {

  calcula(d: Date) {

    return new Date().getFullYear() - d.getFullYear();

  }

}


//Sem padrões (sem boas práticas + arquitetura)

class UserController {
private readonly userService = new UserService();

async getUserAge(req: Request, res: Response) {
const age = this.userService.calculateUserAge(req.body.birthDate);
return res.status(200).json({ age });
}
}


//Não Reutilizável

class UserValidator {
  isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }
}

const validator = new UserValidator();
validator.isValidEmail("exemplo@teste.com"); // precisa criar instância


//Manutenível (baixo acoplamento)

class UserService {
  private readonly repository = new MongoUserRepository();

  async createUser(user: any): Promise<void> {
    await this.repository.save(user);
  }
}


//Sem Robustez (sem tratamento de erros)

class UserService {
constructor(private readonly repository: IUserRepository) {}

async createUser(user: User): Promise<void> {
await this.repository.save(user);
}
}


//Não Testável

class UserService {
  private readonly repository = new UserRepository(); // instanciado dentro da classe

  async createUser(user: User): Promise<void> {
    if (!user.email) {
      throw new Error("Email é obrigatório.");
    }

    // ❌ Salva direto no banco, sem possibilidade de mock
    await this.repository.save(user);
  }
}

// Não Eficiente


async findUserById(id: string): Promise<User | null> {
// ❌ Busca ineficiente: percorre todos os usuários
const users = await this.repository.findAll();
return users.find(user => user.id === id) || null;
}

//Não Escalável

class UserService {
constructor(private readonly repository: IUserRepository) {}

async findUsers() {
// ❌ Busca todos os usuários de uma vez
const users = await this.repository.findAll();
return users;
}
}


//Sem Seguranças

class UserService {
  constructor(private readonly repository: IUserRepository) {}

  async createUser(user: User): Promise<void> {
    // ❌ Sem validação
    // ❌ Sem hash na senha
    await this.repository.save(user);
  }
}
