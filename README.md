# Programa-o-Par-
Sistema de Agenda de Tarefas
import sqlite3
import tkinter as tk
from tkinter import ttk, messagebox

class RepositorioTarefas:
    def __init__(self, nome_banco="tarefas.db"):
        self.conn = sqlite3.connect(nome_banco)
        self.cursor = self.conn.cursor()
        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS tarefas (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nome TEXT NOT NULL,
                descricao TEXT,
                data_inicio TEXT NOT NULL,
                data_final TEXT NOT NULL,
                tipo TEXT NOT NULL,
                situacao TEXT CHECK(situacao IN ('feito', 'não feito')) NOT NULL
            )
        """)
        self.conn.commit()

    def inserir_tarefa(self, nome, descricao, data_inicio, data_final, tipo, situacao):
        self.cursor.execute("""
            INSERT INTO tarefas (nome, descricao, data_inicio, data_final, tipo, situacao)
            VALUES (?, ?, ?, ?, ?, ?)
        """, (nome, descricao, data_inicio, data_final, tipo, situacao))
        self.conn.commit()

    def listar_tarefas(self):
        self.cursor.execute("SELECT * FROM tarefas")
        return self.cursor.fetchall()

    def apagar_tarefas_nao_feitas(self):
        self.cursor.execute("DELETE FROM tarefas WHERE situacao = 'não feito'")
        self.conn.commit()

    def atualizar_situacao_tarefa(self, id_tarefa, nova_situacao):
        self.cursor.execute("UPDATE tarefas SET situacao = ? WHERE id = ?", (nova_situacao, id_tarefa))
        self.conn.commit()

    def buscar_tarefas(self, termo):
        if not termo:
            return self.listar_tarefas()
        termo_like = f"%{termo}%"
        self.cursor.execute("""
            SELECT * FROM tarefas
            WHERE LOWER(nome) LIKE LOWER(?)
               OR LOWER(IFNULL(descricao, '')) LIKE LOWER(?)
               OR LOWER(tipo) LIKE LOWER(?)
        """, (termo_like, termo_like, termo_like))
        return self.cursor.fetchall()

    def fechar_conexao(self):
        self.conn.close()

class App:
    def __init__(self, root):
        self.repo = RepositorioTarefas()
        self.root = root
        self.root.title("Agenda de Tarefas")

        # Frame Cadastro
        frame_cadastro = tk.LabelFrame(root, text="Cadastrar Tarefa", padx=10, pady=10)
        frame_cadastro.pack(fill="x", padx=10, pady=5)

        labels = ["Nome:", "Descrição:", "Data Início (AAAA-MM-DD):",
                  "Data Final (AAAA-MM-DD):", "Tipo:", "Situação:"]
        for i, text in enumerate(labels):
            tk.Label(frame_cadastro, text=text).grid(row=i, column=0, sticky="e")
        self.nome_entry = tk.Entry(frame_cadastro)
        self.descricao_entry = tk.Entry(frame_cadastro)
        self.data_inicio_entry = tk.Entry(frame_cadastro)
        self.data_final_entry = tk.Entry(frame_cadastro)
        self.tipo_entry = tk.Entry(frame_cadastro)
        self.situacao_var = tk.StringVar(value="não feito")
        situacao_opcoes = ttk.Combobox(
            frame_cadastro,
            textvariable=self.situacao_var,
            values=["feito", "não feito"],
            state="readonly"
        )

        entries = [
            self.nome_entry, self.descricao_entry,
            self.data_inicio_entry, self.data_final_entry,
            self.tipo_entry
        ]
        for idx, widget in enumerate(entries):
            widget.grid(row=idx, column=1, padx=5, pady=2)
        situacao_opcoes.grid(row=5, column=1, padx=5, pady=2)

        btn_cadastrar = tk.Button(frame_cadastro, text="Cadastrar", command=self.cadastrar_tarefa)
        btn_cadastrar.grid(row=6, column=0, columnspan=2, pady=10)

        # Frame Busca
        frame_busca = tk.Frame(root)
        frame_busca.pack(fill="x", padx=10, pady=5)
        tk.Label(frame_busca, text="Buscar Tarefas:").pack(side="left")
        self.entrada_busca = tk.Entry(frame_busca)
        self.entrada_busca.pack(side="left", padx=5)
        btn_buscar = tk.Button(frame_busca, text="🔍 Buscar", command=self.buscar_tarefas)
        btn_buscar.pack(side="left")
        btn_limpar = tk.Button(frame_busca, text="🧹 Limpar Busca", command=self.atualizar_lista)
        btn_limpar.pack(side="left", padx=5)

        # Frame Listagem
        frame_listagem = tk.LabelFrame(root, text="Tarefas Cadastradas", padx=10, pady=10)
        frame_listagem.pack(fill="both", expand=True, padx=10, pady=5)
        colunas = ("ID", "Nome", "Descrição", "Início", "Final", "Tipo", "Situação")
        self.tree = ttk.Treeview(frame_listagem, columns=colunas, show="headings", height=10)
        for col in colunas:
            self.tree.heading(col, text=col)
            self.tree.column(col, anchor="center")
        self.tree.pack(fill="both", expand=True)

        # Frame Botões
        frame_botoes = tk.Frame(root)
        frame_botoes.pack(pady=10)
        btn_apagar = tk.Button(
            frame_botoes, text="🗑️ Apagar Tarefas NÃO FEITAS",
            fg="white", bg="red", command=self.apagar_tarefas_nao_feitas
        )
        btn_apagar.grid(row=0, column=0, padx=10)
        btn_alterar = tk.Button(
            frame_botoes, text="🔄 Alterar Situação da Tarefa Selecionada",
            bg="blue", fg="white", command=self.alterar_situacao_tarefa
        )
        btn_alterar.grid(row=0, column=1, padx=10)

        self.atualizar_lista()

    def cadastrar_tarefa(self):
        nome = self.nome_entry.get().strip()
        descricao = self.descricao_entry.get().strip()
        data_inicio = self.data_inicio_entry.get().strip()
        data_final = self.data_final_entry.get().strip()
        tipo = self.tipo_entry.get().strip()
        situacao = self.situacao_var.get()
        if not all([nome, data_inicio, data_final, tipo, situacao]):
            messagebox.showerror("Erro", "Preencha todos os campos obrigatórios!")
            return
        self.repo.inserir_tarefa(nome, descricao, data_inicio, data_final, tipo, situacao)
        messagebox.showinfo("Sucesso", "Tarefa cadastrada com sucesso!")
        self.limpar_campos()
        self.atualizar_lista()

    def atualizar_lista(self):
        self.entrada_busca.delete(0, tk.END)
        self.tree.delete(*self.tree.get_children())
        for tarefa in self.repo.listar_tarefas():
            self.tree.insert("", "end", values=tarefa)

    def buscar_tarefas(self):
        termo = self.entrada_busca.get().strip()
        resultados = self.repo.buscar_tarefas(termo)
        self.tree.delete(*self.tree.get_children())
        for tarefa in resultados:
            self.tree.insert("", "end", values=tarefa)

    def limpar_campos(self):
        for entry in [self.nome_entry, self.descricao_entry, self.data_inicio_entry,
                      self.data_final_entry, self.tipo_entry]:
            entry.delete(0, tk.END)
        self.situacao_var.set("não feito")

    def apagar_tarefas_nao_feitas(self):
        if messagebox.askyesno("Confirmar", "Tem certeza que deseja apagar TODAS as tarefas 'não feitas'?"):
            self.repo.apagar_tarefas_nao_feitas()
            messagebox.showinfo("Feito", "Tarefas 'não feitas' apagadas com sucesso!")
            self.atualizar_lista()

    def alterar_situacao_tarefa(self):
        sel = self.tree.selection()
        if not sel:
            messagebox.showwarning("Aviso", "Selecione uma tarefa da lista.")
            return
        tarefa = self.tree.item(sel[0])["values"]
        id_tarefa, situacao_atual = tarefa[0], tarefa[6]
        nova = "feito" if situacao_atual == "não feito" else "não feito"
        self.repo.atualizar_situacao_tarefa(id_tarefa, nova)
        messagebox.showinfo("Atualizado", f"Situação da tarefa ID {id_tarefa} alterada para '{nova}'.")
        self.atualizar_lista()

    def fechar(self):
        self.repo.fechar_conexao()
        self.root.destroy()

if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.protocol("WM_DELETE_WINDOW", app.fechar)
    root.mainloop()
