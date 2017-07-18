-- phpMyAdmin SQL Dump
-- version 4.6.6
-- https://www.phpmyadmin.net/
--
-- Client :  localhost:3306
-- Généré le :  Ven 14 Juillet 2017 à 21:19
-- Version du serveur :  5.5.42
-- Version de PHP :  5.6.10

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";
-- phpMyAdmin SQL Dump
-- version 4.6.4
-- https://www.phpmyadmin.net/
--
-- Client :  127.0.0.1
-- Généré le :  Mar 18 Juillet 2017 à 17:37
-- Version du serveur :  5.7.14
-- Version de PHP :  5.6.25

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de données :  `asat-cms`
--

-- --------------------------------------------------------

--
-- Structure de la table `menu`
--

CREATE TABLE `menu` (
  `id` int(11) NOT NULL,
  `nom` varchar(255) NOT NULL,
  `description` text,
  `image` varchar(255) DEFAULT NULL,
  `entree` int(11) DEFAULT NULL,
  `plat` int(11) DEFAULT NULL,
  `dessert` int(11) DEFAULT NULL,
  `prix` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `menu`
--

INSERT INTO `menu` (`id`, `nom`, `description`, `image`, `entree`, `plat`, `dessert`, `prix`) VALUES
(1, 'enfant', 'menu enfant', 'plat.jpg', 1, 2, 3, 100),
(2, 'gastronomique', 'menu gastronomique', 'plat.jpg', 6, 7, 8, 200);

--
-- Index pour les tables exportées
--

--
-- Index pour la table `menu`
--
ALTER TABLE `menu`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT pour les tables exportées
--

--
-- AUTO_INCREMENT pour la table `menu`
--
ALTER TABLE `menu`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

--
-- Base de données :  `asat-cms`
--

-- --------------------------------------------------------

--
-- Structure de la table `article`
--

CREATE TABLE `article` (
  `id` int(11) NOT NULL,
  `titre` varchar(255) NOT NULL,
  `content` text NOT NULL,
  `date_created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `date_update` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `id_user` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------


INSERT INTO `article` (`id`, `titre`, `content`, `date_created`, `date_update`, `id_user`) VALUES
(1, 'Article 1', 'Lorem ipsum dolor sit amet, consectetur adipisicing elit. Libero itaque ratione voluptate excepturi repellendus aliquam recusandae architecto, vero nemo quo doloremque quasi odit consectetur rem magnam, aliquid ea quidem deleniti.\r\n\r\nLorem ipsum dolor sit amet, consectetur adipisicing elit. Libero itaque ratione voluptate excepturi repellendus aliquam recusandae architecto, vero nemo quo doloremque quasi odit consectetur rem magnam, aliquid ea quidem deleniti.', '2017-07-17 13:52:14', '0000-00-00 00:00:00', 1),
(2, 'Article 2', 'Lorem ipsum dolor sit amet, consectetur adipisicing elit. Libero itaque ratione voluptate excepturi repellendus aliquam recusandae architecto, vero nemo quo doloremque quasi odit consectetur rem magnam, aliquid ea quidem deleniti.\r\n\r\nLorem ipsum dolor sit amet, consectetur adipisicing elit. Libero itaque ratione voluptate excepturi repellendus aliquam recusandae architecto, vero nemo quo doloremque quasi odit consectetur rem magnam, aliquid ea quidem deleniti.', '2017-07-17 13:52:14', '0000-00-00 00:00:00', 1);


--
-- Structure de la table `category`
--

CREATE TABLE `category` (
  `id` int(11) NOT NULL,
  `name` varchar(100) NOT NULL,
  `date_created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `date_update` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `statut` tinyint(1) NOT NULL DEFAULT '1'
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Structure de la table `groupuser`
--

CREATE TABLE `groupuser` (
  `id` int(11) NOT NULL,
  `name` varchar(40) NOT NULL,
  `date_created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `date_update` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00'
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Structure de la table `livredor`
--

CREATE TABLE `livredor` (
  `id` int(11) NOT NULL,
  `content` text NOT NULL,
  `email` varchar(100) NOT NULL,
  `statut` tinyint(1) NOT NULL DEFAULT '1',
  `name` varchar(100) NOT NULL,
  `date_created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Structure de la table `menu`
--

CREATE TABLE `menu` (
  `id` int(11) NOT NULL,
  `nom` varchar(255) NOT NULL,
  `description` text NOT NULL,
  `image` varchar(255) NOT NULL,
  `entree` int(11) NOT NULL,
  `plat` int(11) NOT NULL,
  `dessert` int(11) NOT NULL,
  `prix` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `menu`
--

INSERT INTO `menu` (`id`, `nom`, `description`, `image`, `entree`, `plat`, `dessert`, `prix`) VALUES
(1, 'enfant', 'menu enfant', 'plat.jpg', 1, 2, 3, 100),
(2, 'gastronomique', 'menu gastronomique', 'plat.jpg', 6, 7, 8, 200);

-- --------------------------------------------------------

--
-- Structure de la table `repas`
--

CREATE TABLE `repas` (
  `id` int(11) NOT NULL,
  `nom` varchar(255) NOT NULL,
  `category` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `repas`
--

INSERT INTO `repas` (`id`, `nom`, `category`) VALUES
(1, 'salade', 1),
(2, 'steak frite', 2),
(3, 'glace', 3),
(4, 'couscous', 2),
(5, 'fruit', 3),
(6, 'tomates', 1),
(7, 'casoulet', 2),
(8, 'yaourt', 3),
(9, 'fromage', 3);

-- --------------------------------------------------------

--
-- Structure de la table `restaurant`
--

CREATE TABLE `restaurant` (
  `id` int(11) NOT NULL,
  `name` varchar(255) NOT NULL,
  `address1` varchar(255) NOT NULL,
  `address2` varchar(255) NOT NULL,
  `postal_code` varchar(7) NOT NULL,
  `city` varchar(100) NOT NULL,
  `country` varchar(50) NOT NULL,
  `statut` tinyint(1) NOT NULL DEFAULT '1',
  `date_created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Structure de la table `schedule`
--

CREATE TABLE `schedule` (
  `id` int(11) NOT NULL,
  `day` int(1) NOT NULL,
  `openning_time` varchar(4) NOT NULL,
  `closing_time` varchar(4) NOT NULL,
  `id_restaurant` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1 ROW_FORMAT=COMPACT;

-- --------------------------------------------------------

--
-- Structure de la table `settings`
--

CREATE TABLE `settings` (
  `id` int(11) NOT NULL,
  `nom` varchar(255) NOT NULL,
  `valeur` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `settings`
--

INSERT INTO `settings` (`id`, `nom`, `valeur`) VALUES
(1, 'nom du site', 'Buffalo grill'),
(2, 'slogan', 'manger c est manger'),
(3, 'logo', 'logo.png'),
(4, 'google maps', '<iframe src=\"https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d5272.2919181837515!2d2.357604020175256!3d48.64532289769136!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x1783cf2150f7aaa2!2sBOUCHERIE+HALAL!5e0!3m2!1sfr!2sfr!4v1500120742880\" width=\"600\" height=\"450\" frameborder=\"0\" style=\"border:0\" allowfullscreen></iframe>'),
(5, 'pays', 'France'),
(6, 'ville', 'Paris'),
(7, 'adresse', '22 rue de Picpus'),
(9, 'code postal', '91700'),
(10, 'telephone', '3456789'),
(11, 'email', 'effe@eefef.fr'),
(12, 'itineraire', 'metro 34 sortie 2');

-- --------------------------------------------------------

--
-- Structure de la table `theme`
--

CREATE TABLE `theme` (
  `id` int(11) NOT NULL,
  `name` varchar(100) NOT NULL,
  `thumbnail` varchar(255) NOT NULL,
  `statut` tinyint(1) NOT NULL,
  `link` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `theme`
--

INSERT INTO `theme` (`id`, `name`, `thumbnail`, `statut`, `link`) VALUES
(1, 'theme1', 'template1.png', 0, ''),
(2, 'theme2', 'template2.png', 1, '');

-- --------------------------------------------------------

--
-- Structure de la table `user`
--

CREATE TABLE `user` (
  `id` int(11) NOT NULL,
  `email` varchar(100) NOT NULL,
  `login` varchar(50) NOT NULL,
  `password` char(60) NOT NULL,
  `status` int(11) NOT NULL DEFAULT '0',
  `date_inserted` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `date_updated` timestamp NULL DEFAULT NULL,
  `id_groupuser` int(11) NOT NULL,
  `token` char(60) DEFAULT NULL,
  `reset_at` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `user`
--

INSERT INTO `user` (`id`, `email`, `login`, `password`, `status`, `date_inserted`, `date_updated`, `id_groupuser`, `token`, `reset_at`) VALUES
(1, 'aaa@aaa.fr', 'anton', '$2y$10$IP7GJW96DiL72jeMj2O.a.7KsBcaFavIGeEVXYogfXyHh7KSXquve', 1, '2017-06-13 10:41:07', '2017-06-13 10:41:07', 1, NULL, NULL),
(2, 'anton.bottt@gg.fr', 'root', '$2y$10$HC9LRTJnEDp2zM6CsKPz4.1U1QwUyQrhm/ast6kvVkiL1.NvESgxy', 1, '2017-06-22 12:41:22', '2017-06-22 12:41:22', 1, NULL, NULL),
(3, 'azdda@dadz.fr', 'azdda', '$2y$10$6MxH0a57dD0ScljOoWAT5O3HX.PjLfKzpHi7ppzVc5PgSUblXT1TW', 0, '2017-07-14 11:08:47', '2017-07-14 11:08:47', 1, '2d9f1f95da3352aafa880df45dcc5aa2e65073ac25727532385eed3bd029', NULL),
(4, 'efzf@fezf.fr', 'efzef', '$2y$10$TloLBMk7G4B3ROiWVma6v.0KCc1QX/5pfPMAlA3vKb1FRPLLaQZnu', 0, '2017-07-14 11:09:29', '2017-07-14 11:09:29', 1, 'c7682f3d29912bc56ca07b8b288538d3efc4c17acb2eed6b76a8ebf4e804', NULL),
(5, 'frfr@fff.fr', 'rfr', '$2y$10$Uk.28UlDA849Cwb5VL7nqOfy3p65i0lTODYhtsvti6BMCJVn/e.C2', 0, '2017-07-14 18:47:08', '2017-07-14 18:47:08', 1, '476a7af6fedb136756a816ee45e5df3773da6d91d059b5b05edd631e78bf', NULL),
(6, 'ddd@ddd.fr', 'dee', '$2y$10$.h9McmqvFC1tcctEoXGz9e4s6MkVcEYOQtpw/gFY3W0dOKZWR3QMy', 0, '2017-07-14 18:49:15', '2017-07-14 18:49:15', 1, 'bf63942ad6c1204bc3cd80e1b276d40c73b5de3c87bfe638ce8824da0bcd', NULL),
(7, 'frrf@ffrf.fr', 'rf', '$2y$10$Ag3qxXvJ2mltFILakWtMLOvKhLniPv.UjPlpP1ZlejZwyslsFX2dy', 0, '2017-07-14 18:51:20', '2017-07-14 18:51:20', 1, 'd33bd4162164b03cc92be18a5796dd95ac92f18d5144fc3f91731baf22a7', NULL),
(8, 'fff@fff.fr', 'rfrf', '$2y$10$z9M98HTkCPxr8vHhSGvfouLRNGzLHMbyimw4cBW5VPKUz/lv8dynW', 0, '2017-07-14 18:53:54', '2017-07-14 18:53:54', 1, 'a38a7619423157a49809384e9a10f707519a8c7c1561ebbdf9a1a90a4cf4', NULL),
(9, 'frff@rfrf.fr', 'rrffr', '$2y$10$Ea180a6cpM.chEoIJ8Soku5yi5XHv.tGPknqwPkAsZO8pmTaQypyq', 0, '2017-07-14 18:55:38', '2017-07-14 18:55:38', 1, '7c6e65995aee1a235c815802149819e1fd5806740786465ef0bc7d424510', NULL),
(10, 'ererr@ffr.fr', 'rerer', '$2y$10$hQDBCIfKM03MbGrgFwfoU./nWx2mYaBantKhIrAtPzTUy1bOvxQhO', 0, '2017-07-14 18:57:21', '2017-07-14 18:57:21', 1, '4ff67e43a0e288c63daa540e6298b06996bd73da68fbbd9022bfc4984b92', NULL),
(11, 'zeez@ded.fr', 'aze', '$2y$10$e87M1b5nH/zFS6hpLD4mbOnomIniUm4vf6BfHHzFowfo.qkP2fV4C', 1, '2017-07-14 19:04:16', '2017-07-14 19:04:16', 1, NULL, NULL);

--
-- Index pour les tables exportées
--

--
-- Index pour la table `article`
--
ALTER TABLE `article`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `category`
--
ALTER TABLE `category`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `groupuser`
--
ALTER TABLE `groupuser`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `livredor`
--
ALTER TABLE `livredor`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `menu`
--
ALTER TABLE `menu`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `repas`
--
ALTER TABLE `repas`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `restaurant`
--
ALTER TABLE `restaurant`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `schedule`
--
ALTER TABLE `schedule`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `settings`
--
ALTER TABLE `settings`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `theme`
--
ALTER TABLE `theme`
  ADD PRIMARY KEY (`id`);

--
-- Index pour la table `user`
--
ALTER TABLE `user`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT pour les tables exportées
--

--
-- AUTO_INCREMENT pour la table `article`
--
ALTER TABLE `article`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `category`
--
ALTER TABLE `category`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `groupuser`
--
ALTER TABLE `groupuser`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `livredor`
--
ALTER TABLE `livredor`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `menu`
--
ALTER TABLE `menu`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
--
-- AUTO_INCREMENT pour la table `repas`
--
ALTER TABLE `repas`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;
--
-- AUTO_INCREMENT pour la table `restaurant`
--
ALTER TABLE `restaurant`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `schedule`
--
ALTER TABLE `schedule`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT pour la table `settings`
--
ALTER TABLE `settings`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;
--
-- AUTO_INCREMENT pour la table `theme`
--
ALTER TABLE `theme`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
--
-- AUTO_INCREMENT pour la table `user`
--
ALTER TABLE `user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=12;