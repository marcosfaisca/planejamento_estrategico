<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Mecanizado de Planejamento Integrado</title>

    style.css
</head>
<body>

    <!-- SIDEBAR -->
    <aside class="sidebar">

        <div class="logo">
            <h2>SCON</h2>
            <span>Planejamento Integrado</span>
        </div>

        <nav class="menu">
            <ul>
                <li>#Dashboard Executivo</a></li>
                <li>#Planejamento</a></li>
                <li>#Elétrica</a></li>
                <li>#Instrumentação</a></li>
                <li>#Telecom</a></li>
                <li>#Documentos SIGEM</a></li>
                <li>#Relatórios</a></li>
                <li>#Configurações</a></li>
            </ul>
        </nav>

    </aside>

    <!-- CONTEÚDO PRINCIPAL -->
    <main class="main-content">

        <!-- TOPO -->
        <header class="topbar">

            <div class="page-title">
                <h1>Dashboard Executivo</h1>
                <p>Visão Geral do Projeto</p>
            </div>

            <div class="user-area">
                <button>Novo Registro</button>
                <div class="user-profile">
                    img/user.png
                    <span>Administrador</span>
                </div>
            </div>

        </header>

        <!-- DASHBOARD -->
        <section class="dashboard">

            <!-- KPIs -->
            <div class="kpi-grid">

                <div class="kpi-card">
                    <h3>Valor Contratado</h3>
                    <p>R$ 0,00</p>
                </div>

                <div class="kpi-card">
                    <h3>Avanço Físico</h3>
                    <p>0%</p>
                </div>

                <div class="kpi-card">
                    <h3>Documentos</h3>
                    <p>0</p>
                </div>

                <div class="kpi-card">
                    <h3>Pendências</h3>
                    <p>0</p>
                </div>

            </div>

            <!-- GRÁFICOS -->
            <div class="charts-grid">

                <div class="chart-card">
                    <h3>Curva S</h3>
                    <div class="chart-container"></div>
                </div>

                <div class="chart-card">
                    <h3>Avanço por Disciplina</h3>
                    <div class="chart-container"></div>
                </div>

            </div>

        </section>

        <!-- MÓDULO EAP -->
        <section class="module">

            <div class="module-header">
                <h2>Resumo EAP</h2>

                <div class="filters">
                    <input type="text" placeholder="Pesquisar...">
                    <select>
                        <option>Todas Disciplinas</option>
                    </select>
                    <button>Filtrar</button>
                </div>
            </div>

            <div class="table-container">

                <table>

                    <thead>
                        <tr>
                            <th>
